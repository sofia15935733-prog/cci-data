# cci-data
物調指數自動抓取
#!/usr/bin/env python3
"""營造工程物價指數（CCI）自動抓取：前 10 張表（總指數銜接表另計）。

用法：
    python crawl_cci.py              # 抓取並更新 cci.json
    python crawl_cci.py --dry-run    # 只抓取與檢查，不寫檔

做法：對平台的 PartialPriceClassesList.aspx 送出與瀏覽器相同的查詢（POST JSON），
把回傳的 HTML 表格依「欄位名稱」對應成固定代號，合併進 cci.json。
只要有任何一項檢查不通過（欄位對不上、月份不一致、同一欄在不同查詢的數字不同……），
就會直接報錯結束，不會把可疑資料寫進檔案。
"""
import argparse
import datetime as dt
import json
import os
import pathlib
import re
import sys
import time
from html.parser import HTMLParser

import requests

URL = os.environ.get("CCI_URL", "https://www.stat.gov.tw/CCI/CCI_Site/CCIPrice/PartialPriceClassesList.aspx")
REFERER = "https://www.stat.gov.tw/CCI/CCI_Site/index.aspx"
BEGIN = (2023, 9)                      # 西元年月，等於民國 112/09
OUT = pathlib.Path(os.environ.get("CCI_OUT", "cci.json"))
IDS_FILE = pathlib.Path(os.environ.get("CCI_IDS", "cci_ids.json"))
SLEEP = float(os.environ.get("CCI_SLEEP", "1.5"))   # 每次查詢之間等待秒數，避免對平台造成負擔

# 欄位代號 → 平台表頭名稱（比對時會忽略空白與中括號）
COLS = {
    "N2cem": "不含2.預拌混凝土之水泥及其製品類指數",
    "Nmet": "不含16.鋼筋、17.型鋼、18.鋼板之金屬製品類指數",
    "Nasp71": "不含71.瀝青混凝土之瀝青及其製品類指數",
    "Tex5": "不含2.預拌混凝土、16.鋼筋、17.型鋼、18.鋼板、71.瀝青混凝土之總指數",
    "S2": "2.預拌混凝土指數", "S16": "16.鋼筋指數", "S17": "17.型鋼指數",
    "S18": "18.鋼板指數", "S71": "71.瀝青混凝土指數",
    "Tex2": "不含2.預拌混凝土之總指數",
    "Mex16": "不含16.鋼筋之金屬製品類指數", "Tex16": "不含16.鋼筋之總指數",
    "Mex17": "不含17.型鋼之金屬製品類指數", "Tex17": "不含17.型鋼之總指數",
    "Mex18": "不含18.鋼板之金屬製品類指數", "Tex18": "不含18.鋼板之總指數",
    "Tex71": "不含71.瀝青混凝土之總指數",
    "TexGMA": "不含砂石及級配類、金屬製品類、瀝青及其製品類之總指數",
    "G": "砂石及級配類指數", "M": "金屬製品類指數", "A": "瀝青及其製品類指數",
    "TexG": "不含砂石及級配類之總指數", "TexM": "不含金屬製品類之總指數", "TexA": "不含瀝青及其製品類之總指數",
}


def norm(s):
    return re.sub(r"[\s\[\]【】()（）]", "", s)


KEYOF = {norm(v): k for k, v in COLS.items()}

# (名稱, 查詢條件, 預期欄位)。@G/@M/@A 代表「單一中分類」，代號第一次執行時自動找出。
TABLES = [
    ("t1", {"CategoriesId": "2,16,17,18,71"}, ["N2cem", "Nmet", "Nasp71", "Tex5", "S2", "S16", "S17", "S18", "S71"]),
    ("t2", {"CategoriesId": "2"}, ["N2cem", "Tex2", "S2"]),
    ("t3", {"CategoriesId": "16"}, ["Mex16", "Tex16", "S16"]),
    ("t4", {"CategoriesId": "17"}, ["Mex17", "Tex17", "S17"]),
    ("t5", {"CategoriesId": "18"}, ["Mex18", "Tex18", "S18"]),
    ("t6", {"CategoriesId": "71"}, ["Nasp71", "Tex71", "S71"]),
    ("t7", {"CategoryIds": "8,7,14"}, ["TexGMA", "G", "M", "A"]),
    ("t8", {"CategoryIds": "@G"}, ["TexG", "G"]),
    ("t9", {"CategoryIds": "@M"}, ["TexM", "M"]),
    ("t10", {"CategoryIds": "@A"}, ["TexA", "A"]),
]
MID_TARGETS = {"G": {"TexG", "G"}, "M": {"TexM", "M"}, "A": {"TexA", "A"}}


class CrawlError(Exception):
    pass


# ---------- HTML 表格解析 ----------
class _Tbl(HTMLParser):
    def __init__(self):
        super().__init__()
        self.rows, self._row, self._cell = [], [], None

    def _flush(self):
        if self._row:
            self.rows.append(self._row)
        self._row = []

    def handle_starttag(self, tag, attrs):
        if tag == "tr":
            self._flush()
        elif tag in ("td", "th"):
            self._cell = []

    def handle_endtag(self, tag):
        if tag in ("td", "th") and self._cell is not None:
            self._row.append("".join(self._cell).strip())
            self._cell = None
        elif tag == "table":
            self._flush()

    def handle_data(self, data):
        if self._cell is not None:
            self._cell.append(data)

    def close(self):
        super().close()
        self._flush()


def parse_table(page_html):
    """回傳 (欄位代號清單, {年/月: {代號: 數值}})。標題對不上的欄位會丟出錯誤。"""
    p = _Tbl()
    p.feed(page_html)
    p.close()
    if len(p.rows) < 2:
        raise CrawlError("回傳內容沒有表格資料")
    header, body = p.rows[0], p.rows[1:]
    keys = []
    for h in header[1:]:
        k = KEYOF.get(norm(h))
        if not k:
            raise CrawlError(f"無法辨識的欄位名稱：{h}")
        keys.append(k)
    data = {}
    for r in body:
        if not re.fullmatch(r"\d{2,3}/\d{2}", r[0].strip()):
            continue
        if len(r) != len(header):
            raise CrawlError(f"{r[0]} 這一列欄位數量不對（{len(r)}，應為 {len(header)}）")
        data[r[0].strip()] = {k: float(v.replace(",", "")) for k, v in zip(keys, r[1:])}
    if not data:
        raise CrawlError("表格裡沒有任何「年/月」資料列")
    return keys, data


# ---------- 查詢 ----------
def new_session():
    s = requests.Session()
    s.headers.update({
        "Referer": REFERER,
        "X-Requested-With": "XMLHttpRequest",
        "Accept": "application/json, text/javascript, */*; q=0.01",
        "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Safari/537.36",
    })
    return s


def query(sess, sel, end):
    data = {
        "CategoriesId": sel.get("CategoriesId", ""),
        "CategoryIds": sel.get("CategoryIds", ""),
        "CategoryType": "PCLS",
        "CorrespondsBYr": BEGIN[0], "CorrespondsBMn": BEGIN[1],
        "CorrespondsEYr": end[0], "CorrespondsEMn": end[1],
    }
    # 與瀏覽器送出的格式相同：外層 JSON，data 欄位是「字串化的 JSON」
    body = json.dumps({"cmd": "DwExL", "data": json.dumps(data, separators=(",", ":"))}, separators=(",", ":"))
    r = sess.post(URL, data=body.encode("utf-8"), timeout=60)
    r.raise_for_status()
    j = json.loads(r.content.decode("utf-8-sig"))
    return parse_table(j.get("PageHtml") or "")


def month_add(ym, delta):
    y, m = ym
    n = y * 12 + (m - 1) + delta
    return (n // 12, n % 12 + 1)


def taiwan_today():
    return dt.datetime.now(dt.timezone(dt.timedelta(hours=8)))


def find_end(sess):
    """從「本月」往前找，直到平台願意回傳資料（尚未發布的月份可能報錯或沒資料）。"""
    now = taiwan_today()
    cur = (now.year, now.month)
    last_err = None
    for back in range(0, 4):
        end = month_add(cur, -back)
        try:
            keys, data = query(sess, TABLES[0][1], end)
            print(f"查詢結束月份 {end[0]}/{end[1]:02d} 成功，最新一筆 {sorted(data)[-1]}")
            return end
        except (requests.RequestException, CrawlError, ValueError) as e:
            last_err = e
            print(f"查詢到 {end[0]}/{end[1]:02d} 失敗（{e}），改試前一個月")
        time.sleep(SLEEP)
    raise CrawlError(f"連續 4 個月份都查不到資料，最後錯誤：{last_err}")


def load_ids():
    if IDS_FILE.exists():
        return json.loads(IDS_FILE.read_text(encoding="utf-8"))
    return {}


def discover_ids(sess, end, ids):
    """逐一試 1～40 號中分類，依回傳欄位名稱找出 砂石(G)、金屬(M)、瀝青(A) 的代號。"""
    need = [k for k in MID_TARGETS if k not in ids]
    if not need:
        return ids
    print("尚未知道中分類代號，開始逐一試探：", need)
    for i in range(1, 41):
        if not need:
            break
        try:
            keys, _ = query(sess, {"CategoryIds": str(i)}, end)
        except (requests.RequestException, CrawlError, ValueError):
            time.sleep(SLEEP)
            continue
        for k in list(need):
            if set(keys) == MID_TARGETS[k]:
                ids[k] = i
                need.remove(k)
                print(f"  代號 {i} → {COLS[k]}")
        time.sleep(SLEEP)
    if need:
        raise CrawlError(f"找不到這些中分類的代號：{need}")
    IDS_FILE.write_text(json.dumps(ids, ensure_ascii=False, indent=1), encoding="utf-8")
    return ids


def run(dry=False):
    sess = new_session()
    end = find_end(sess)
    ids = discover_ids(sess, end, load_ids())
    # 檢查：表 7 用的 8,7,14 應該剛好就是 G/M/A 的代號
    if {int(x) for x in TABLES[6][1]["CategoryIds"].split(",")} != {ids["G"], ids["M"], ids["A"]}:
        print(f"注意：表 7 的代號 8,7,14 與找到的代號 {ids} 不同，欄位名稱檢查會確認結果是否正確。")

    months, seen = {}, {}
    for name, sel, expect in TABLES:
        sel = {k: re.sub(r"@([GMA])", lambda m: str(ids[m.group(1)]), v) for k, v in sel.items()}
        time.sleep(SLEEP)
        keys, data = query(sess, sel, end)
        if set(keys) != set(expect):
            raise CrawlError(f"{name} 欄位與預期不符：收到 {sorted(keys)}，預期 {sorted(expect)}")
        last = sorted(data)[-1]
        print(f"{name}: {len(data)} 個月，最新 {last}")
        for ym, vals in data.items():
            for k, v in vals.items():
                if (ym, k) in seen and abs(seen[(ym, k)][0] - v) > 0.005:
                    raise CrawlError(f"同一欄位在不同查詢的數字不同：{ym} {COLS[k]}：{seen[(ym, k)]} vs {name}:{v}")
                seen[(ym, k)] = (v, name)
            months.setdefault(ym, {}).update(vals)
    lasts = {name: None for name, _, _ in TABLES}
    # 每個月都應該有完整的 24 個欄位
    for ym, vals in months.items():
        if set(vals) != set(COLS):
            raise CrawlError(f"{ym} 欄位不完整，缺少：{sorted(set(COLS) - set(vals))}")

    old = {}
    if OUT.exists():
        old = json.loads(OUT.read_text(encoding="utf-8")).get("months", {})
    if old and max(months) < max(old):
        raise CrawlError(f"新抓到的最新月份（{max(months)}）比現有檔案（{max(old)}）還舊，不覆蓋。")
    merged = {**old, **months}
    newest = sorted(months)[-3:]
    changed = [(ym, k) for ym in old if ym in months for k in COLS if ym < newest[0] and old[ym].get(k) != months[ym].get(k)]
    if changed:
        print(f"提醒：有 {len(changed)} 格較早月份的數值和舊檔不同（平台可能已修正），例如 {changed[:3]}")
    added = sorted(set(months) - set(old))
    print(f"完成：共 {len(merged)} 個月，新增 {added if added else '無'}")
    if old == merged:
        print("資料沒有變動，不更新 cci.json。")
        return
    if dry:
        print("（--dry-run，沒有寫檔）")
        return
    OUT.write_text(json.dumps({
        "updated": taiwan_today().isoformat(timespec="seconds"),
        "base": "民國110年=100",
        "source": "行政院主計總處 營造工程物價指數(CCI)計算平台",
        "months": {k: merged[k] for k in sorted(merged)},
    }, ensure_ascii=False, indent=1), encoding="utf-8")


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--dry-run", action="store_true")
    a = ap.parse_args()
    try:
        run(a.dry_run)
    except CrawlError as e:
        sys.exit(f"失敗：{e}")
        
