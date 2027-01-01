# 正三角形詰め込み（Triangles in Triangles）の記録探索

一辺 1 の正三角形 n 枚を、重ならないように（回転自由）できるだけ小さい正三角形に詰める問題。
記録は [Erich Friedman's Packing Center](https://erich-friedman.github.io/packing/triintri/) にまとまっている。

当面の目標は n=44 の更新。

| 出典 | s |
|---|---|
| Yanis Gomes (2026-10, サイト掲載) | 6.93069+ |
| @ootamato (2026-10-10, [X](https://x.com/ootamato/status/2108885411510804611)) | 6.9303828（`seeds/n44_ootamato.txt`） |

## 表現

各ピースは `x y theta`（重心と回転角）。頂点 k は角度 `theta + 90° + 120°·k`、外接円半径 `1/√3`。
容器は `(0,0), (S,0), (S/2, S·√3/2)`。ファイル形式は `#` コメント行のあと `n S`、続いて n 行の `x y theta`。

## 構成

- `src/tripack.cpp` — 探索本体（C++17、依存なし）
  - 重なりは分離軸定理（SAT）で測り、二乗和をペナルティにする
  - L-BFGS で `S + μ·P` を最小化して容器を押し縮める（μ を 10 → 1e9 と上げて硬くしていく）
  - 角を丸めた三角形（blob）から硬い三角形へ変形させる段階も選べる
  - `polish`: S を二分探索し、指定した隙間（既定 1e-10）を保つ最小の容器まで締める
  - `bh`: basin hopping（容器を少し広げて摂動 → 再圧縮 → Metropolis 判定）
  - `search`: 格子から k²−n 枚抜いた配置やランダム配置から多数回スタート
- `tools/verify.py` — 倍精度 SAT と 60 桁 Decimal の 2 通りで検証。`--standalone` で配布用の検証スクリプトを出力
- `tools/render.py` — SVG/PNG 描画（格子向きのピースは青、傾いたピースは橙）
- `seeds/` — 探索の出発点
- `results/` — 見つかった配置

## 使い方

```bash
g++ -O3 -march=native -std=c++17 -o build/tripack src/tripack.cpp

./build/tripack check  --in seeds/n44_ootamato.txt
./build/tripack polish --in seeds/n44_ootamato.txt --out /tmp/p.txt
./build/tripack bh     --in seeds/n44_ootamato.txt --out results/n44_bh.txt --time 3600 --seed 1
./build/tripack search --n 44 --init lattice --out results/n44_lat.txt --time 3600 --seed 2

python3 tools/verify.py results/n44_bh.txt --standalone verify_n44.py
python3 tools/render.py results/n44_bh.txt n44.svg --png n44.png
```

`gradcheck` で解析勾配を差分と照合できる（`./build/tripack gradcheck --n 20 --r 0.1`）。

## これまでの結果（2026-10-10）

### n=44（目標 6.9303828 未満）

| 系統 | 特徴 | 最良 S | ファイル |
|---|---|---|---|
| F3 | 中ほどを横断する約 5.5° 傾いた帯 + 下段の縦向き菱形 | 6.9303828（@ootamato） | `seeds/n44_ootamato.txt` |
| F3 | 同じ帯構造の別配置（今回の最良） | 6.9304010 | `seeds/n44_band_6.930401.txt` |
| F4 | 同じ角度の帯、菱形が上部 | 6.9304097 | `seeds/n44_f4_6.930410.txt` |
| F3 | 種なしの pool が独力で発見 | 6.9304173 | `seeds/n44_f3_pool_6.930417.txt` |
| F1 | 上 4 段が格子（Gomes 解と同系統） | 6.9305411 | `seeds/n44_f1_6.930541.txt` |
| F2 | 中央の小さな乱れ領域 | 6.9307257 | `results/n44_f2_pool_6.930726.txt` |

約 20 コア時間の探索では 6.9303828 は更新できていない（自前の最良は 6.9304010、差 1.8e-5）。
@ootamato 解からの basin hopping（2 時間・約 75 万試行）でも改善なし。帯を持つ配置は
6.93038〜6.93045 に多数あり、その中で @ootamato 解が最良。

### n=31（サイト記録 5.90751, Yanis Gomes）

pool 探索と basin hopping で 5.9075215（`results/n31_5.9075215.txt`、記録まで 1.15e-5）。
basin hopping 2 本（計約 93 万試行）が同じ値に収束したので、この系統の局所最適とみられる。

### n=45（サイト記録 6.95922, Maurizio Morandi）

20 分の試行で 6.961842。

## 続け方

```bash
# 帯構造の解を種にした交叉探索（数時間単位で回す）
./build/tripack pool --n 44 --pool 12 --init mix --time 14400 --seed 1 --out results/n44_pool.txt \
  --seeds seeds/n44_ootamato.txt,seeds/n44_f3_pool_6.930417.txt,seeds/n44_f4_6.930410.txt

# 種なしの交叉探索（F3 系統はこれで独力で見つかった）
./build/tripack pool --n 44 --pool 10 --init mix --time 14400 --seed 2 --out results/n44_pool2.txt
```

`--seed` を変えたプロセスをコア数だけ並べると効率がよい。

## 円を正多角形に詰める（Packomania）

[Packomania](https://www.packomania.com/) の「circles in a regular polygon」のうち、2020 年 12 月から
更新が止まっている正 7・9・10・11・12・13・14・15・17 角形（N≤48、15 角形は N≤122）が対象。
記録表は `circles/records/` に保存してある（容器は外接円半径 1、底辺が水平）。

- `src/circpack.cpp` — 円用ソルバ。単位円を詰める正多角形の外接円半径 R を最小化（Packomania の半径は r = rc/R）
  - `sweep`: N の範囲を巡回し、N−1 の最良解に円を 1 個足したもの・N+1 から 1 個抜いたもの・ランダム配置を
    初期解に basin hopping。改善が出たら N±1 を再訪問する
- `tools/campaign.py` — 複数の sweep を時間を区切って回し続ける司令塔。記録との比較を `summary.log` に残す
- `tools/circ.py` — 50 桁精度の検証（`verify`）、提出用 `.pck` の出力（`export`）、記録との比較（`status`）、描画（`render`）
- `tools/exact_verify.py` — 浮動小数点を使わない厳密な検証（下記）
- `tools/circ_submit.py` / `tools/circ_results.py` — 改善の書き出し・同期。どちらも厳密検証を通ったものだけを扱う

### 厳密な検証

`.pck` の半径と座標は有限小数なので、正確な有理数として読む。
- 円どうし: `dx² + dy² ≥ (2r)²` を整数演算で判定（丸めなし）
- 円と辺: 辺の法線と内接円半径は cos/sin(π/k の倍数) で無理数なので、真値を必ず含む有理区間で挟む。
  π はマチンの公式（交代級数の部分和が真値を挟む）、cos/sin はテイラー多項式とラグランジュ剰余 `|t|^n/n!`
  で上下から押さえ、端点は外向きにだけ丸める。判定は区間の不利な側の端で行う

VALID はそのまま「全円が閉じた多角形内にあり、互いに重ならない」ことの証明になる。なお Packomania に
公開されている記録の座標（小数 12 桁）をこの方法で調べると、丸めの分だけ 1e-12 程度の重なり・はみ出しがあり、
厳密には成立しないものが多い（表の値は 1e-12 程度の精度の値）。

```bash
g++ -O3 -march=native -std=c++17 -o build/circpack src/circpack.cpp
python3 tools/campaign.py --root /tmp/camp --workers 4 --slice 900 --hours 10 --ext 100
python3 tools/circ.py status --code chp --dir /tmp/camp/chp
python3 tools/circ.py export /tmp/camp/chp/40.txt --name "Your Name" --out chp40.pck
```

## 有名問題への挑戦（2026-10-12〜）

### 正方形を正方形に詰める（Squares in Squares）

一辺 1 の正方形 n 個を入れる最小の正方形の一辺 s。現在の記録表は The Squares Project の登録簿
（https://github.com/jlevy/squares、2026 年 8 月から、n = 1..324 の最良既知配置を厳密な座標つきで登録）。
Erich Friedman のページを David Ellsworth が引き継いだ表（https://kingbird.myphotos.cc/packing/squares_in_squares.html）は
2026-09-24 で更新が止まっている。

**訂正（2026-10-12）**: 最初は Ellsworth のページだけを記録とみなして比較し、n = 180, 236, 237, 241, 263, 305 の
新配置などを「記録更新」と報告したが、登録簿にはそれらすべてより良い配置が既に登録されていた。
それらは `squares/superseded/` に移し、以後は登録簿を基準にしている（`squares/RESULTS.md`）。

- `squares/records.txt` — 登録簿の s（`tools/sq_register.py` で 2026-10-12 の状態から取り込み、n = 1..324）
- `squares/records_ellsworth_2026-09-24.txt` — Ellsworth のページの s（図の SVG を Ellsworth の
  `parse_svg_packing.py`（https://github.com/Davidebyzero/packing_squares_in_squares__tools）で座標に変換）
- `src/sqpack.cpp` — ソルバ。正方形 i, j の重なりは分離軸 4 本の上での射影の重なり
  `1/2 + (|cos Δ| + |sin Δ|)/2 − max|d·u|`（Δ は角度差）で、その二乗をペナルティにする。容器は
  `|x| + (|cos t| + |sin t|)/2 ≤ s/2`。圧縮（s + μP の最小化）→ 二分法で s を詰める研磨 → basin hopping
  （ゆすり・局所変形・穴への移動・回転・傾きの解消/付与）。`search --in` で既存解から、`--n` でランダム初期配置から
- `tools/sq_campaign.py` — n ごとに時間を区切って回す司令塔（改善の出た n に時間を寄せる）
- `tools/sq_verify.py` — 厳密検証。各正方形の回転を有理数 u（tan(t/2) の 1e-30 以内）で
  `cos = (1−u²)/(1+u²)`, `sin = 2u/(1+u²)` と表すと、ちょうど一辺 1 の正方形で頂点も有理数になる。
  壁 `|x| + (|cos|+|sin|)/2 ≤ s/2` と、中心間が √2 未満の全組の分離軸判定 `max|d·u| ≥ 1/2 + (|cos Δ|+|sin Δ|)/2`
  （cos Δ, sin Δ も有理数）を有理数演算だけで判定する
- `tools/sq_export.py` — Ellsworth のツール（`check_packing.py`）の形式で書き出す
- `tools/sq_register.py` — 登録簿の配置（4 種類の表現）を sqpack の形式と `records.txt` に変換する
- `tools/sq_results.py` — 登録簿を下回った解を厳密検証して `squares/best/` に入れ、`squares/RESULTS.md` を書く

結果の区別: 登録簿の配置をそのまま局所最適化（研磨）しただけで記録を下回るものを「refinement」、
探索で研磨後の値よりさらに良い配置が見つかったものを「improvement」と呼ぶ。

```bash
g++ -O3 -march=native -std=c++17 -o build/sqpack src/sqpack.cpp
./build/sqpack search --n 17 --out /tmp/sq17.txt --time 120          # ランダム初期配置から
./build/sqpack search --in rec/301.txt --out /tmp/sq301.txt --time 600  # 記録の配置から
python3 tools/sq_campaign.py --root /tmp/sqcamp --records squares/records.txt --workers 3 --slice 300 --hours 10
python3 tools/sq_verify.py /tmp/sqcamp/best/301.txt
```

### 円を円・正方形に詰める（Packomania cci / csq）

`circpack` は `--k 0` で円の容器を扱う。正方形は正 4 角形で、Packomania の csq は一辺 1（外接円半径 √2/2）
なので `--rc 0.7071067811865476` を渡す。記録の座標は Packomania の `cci_coords.tar.gz` / `csq_coords.tar.gz` から
`tools/pm_seeds.py` で種に変換する。`tools/exact_verify.py` は K=0（単位円）と K=4（単位正方形 [−1/2, 1/2]²）を
有理数演算だけで判定する。司令塔は `tools/campaign.py --jobs "cci:401-500,..."` で範囲を指定し、
`--only-dir DIR`（DIR/cci.txt に訪れる N を列挙）で対象を絞れる。

結果（2026-10-13、4 コアで約 36 時間、`circles/RESULTS.md`、全件 `exact_verify.py` で証明済み）:
- cci（記録表は 2024-12-25 以降不変）で 333 サイズが記録を上回った。うち 111 件は探索で見つけた新しい配置
  （改善幅の中央値 5e-6、最大 N=1248 の +3.0e-5）、222 件は公開配置の研磨だけで +1e-7 以上上回るもの。
- 上回った記録の 330 件は Packomania 自身のプログラム（表の参照 [31]）によるもの。2024 年の研究グループの記録を
  上回ったのは N=411, 572, 704 の 3 件だけで、N≤400 は 1 件も上回れていない。
- csq（N≤400）は改善なし。正方形を正方形には上記の通り登録簿を一つも超えられていない。

### 球を球・立方体に、超球を超球に詰める（Packomania ssp / scu / hsp4〜hsp6）

- `src/spack.cpp` — d 次元のソルバー（単位球を半径 R の球、または [−R, R]^d の立方体に詰める）。円の
  `circpack` と同じ罰則・圧縮・二分法・basin hopping・N±1 の種に加えて、D_d 格子（3 次元では面心立方格子）を
  ランダムに回転・平行移動して容器で切り抜いた初期配置を使う
- `tools/pm_seeds_nd.py` — Packomania の座標を種に変換する。公開ファイルの欠陥：ssp は最後の球の座標が空欄
  （spack が最も広い隙間に補う）、hsp5 / hsp6 は 4 列しか座標がない（種にできない）
- `tools/sphere_results.py` — `verify`（書き出した値を有理数だけで判定：球 x·x ≤ (1−r)²、立方体 |x_k| ≤ 1/2−r、
  全組 |x_i−x_j|² ≥ (2r)²）と `sync`（記録を上回った解を `spheres/best/` に入れ `spheres/RESULTS.md` を書く）
- `tools/campaign.py` は `--jobs "hsp4:1-100,ssp:101-200,..."` でこれらの表も回せる。`--until` で終了時刻を指定
- `tools/campaign.py --jobs-file FILE` はジョブ一覧をスライスごとに読み直す（走らせたまま追加・削除・重み変更できる）
- `tools/target_sizes.py` — 記録の弱そうなサイズを選んで `--only-dir` 用の一覧を書く。記録の密度 n·r^d を
  前後 8 サイズの中央値と比べ、低い順に一定割合を残す。cci の N=401〜1300 では密度が低い 5 分の 1 のサイズは
  180 件中 38 件が探索で上回れたのに対し、高い 5 分の 1 は 11 件だった

### 半円・四分円・直角二等辺三角形（Packomania csc / ccq / crt）

`circpack --k -1 / -2 / -3` で半円 x²+y² ≤ 1, y ≥ 0（csc）、四分円 x²+y² ≤ 1, x, y ≥ 0（ccq）、
直角二等辺三角形 x, y ≥ 0, x+y ≤ 1（crt）を扱う。いずれも円板と半平面の交わりとして罰則を計算し、
座標は Packomania の座標ファイルと同じ向き（`tools/pm_seeds.py` でそのまま種になる）。
`tools/exact_verify.py` はこの 3 つも有理数だけで判定する（斜辺は 1−x−y ≥ 0 かつ (1−x−y)² ≥ 2r²）。
公開記録の研磨は N=1〜40 の全サイズで記録を 5e-12 以内で再現し、壁へ 2e-9 押し出した配置は検証で落ちる。

記録表は crt と ccq が 2018-06-21 から更新なしで、crt の 299 件中 251 件は 2009〜2010 年の
E. Specht のプログラム、ccq の 600 件中 489 件は 2010 年 10〜12 月の一つの出典による
（`circles/records/README.md`）。csc は 2026 年 9 月に 10 件が更新された（その 10 件の座標ファイルは空）。

長方形 1×a（Packomania crc_100〜crc_800、a = 0.1〜0.8、|x| ≤ 1/2, |y| ≤ a/2）は `circpack --k -1000-1000a`
（例：a = 0.5 は `--k -1500`）。座標ファイル名が違うので種は `tools/pm_seeds.py crc_500 ... --pattern
"crc{n}_0.500000000000.txt"` で作る。8 表とも 2018-06-21 から更新がなく、記録の大半は 1999〜2010 年の
E. Specht のプログラム（crc_100 は 200 件中 175 件、crc_500 は 300 件中 268 件）。

### 探索（2026-10-14〜28、10/21 に一週間延長）の結果

半円・四分円・直角二等辺三角形・長方形 8 種・正八角形（Packomania の csc / ccq / crt / crc_100〜800 / coc）、
円を円・正方形に詰める cci / csq の大きい N、球・立方体・4〜6 次元超球（ssp / scu / hsp4〜hsp6）を探索した。
記録を上回った配置の数は [`WEEK_2026-10.md`](WEEK_2026-10.md) にまとめてある（`tools/week_report.py` が
`circles/best/` と `spheres/best/` から作る）。探索が自力で見つけた配置と、公開配置の局所最適化だけで上回ったもの
（研磨のみ）は分けて数えている。実行環境が止まっていた時間が約 86 時間あり（10/17 17:45〜10/20 14:25 UTC の約 69 時間ほか）、
探索に使えたのは 14 日弱のうち約 11 日分。

比べた記録表は 2026-10-28 に取り直した公開版（`circles/records/README.md`）。取り直すと立方体 `scu` だけが 10/17 に
更新されていて、10/14 時点の表に対して上回っていた 105 件のうち 12 件は新しい表に追い越されていた（93 件になった。
追い越された 12 件は `spheres/RESULTS.md` の末尾に別掲）。他の表は半径が変わっていなかった。Packomania には
他の人が送った未処理の候補が数千件あり（2026-10-08 の保留一覧：半円 約 200、四分円 約 700、直角二等辺三角形
約 260、長方形 約 780、正方形 約 810 件。件数は候補の数で、改善とは限らない）、公開前なので比べられていない。
ここでいう「記録を上回った」は「公開済みの記録表より良い」ことで、記録として受理される保証はない。
Packomania へは何も提出していない（提出は名前入りの `.pck` を zip にして送る方式で、10 月は提出を控える案内が出ている。
`tools/circ_submit.py` が `.pck` と zip の用意まではできる）。

### 2026-11-02〜12-02：一ヶ月の追加探索

同じ探索をさらに一ヶ月続けた（2026-12-02 00:20 UTC に終了）。

結果（記録表は終了時に取り直したもの。全件、有理数だけの厳密判定で検証済み）:

| | 開始時（11-02） | 終了時（12-02） |
|---|---|---|
| 円：記録を上回る（`circles/RESULTS.md`） | 3,056 | 2,908 |
| 円：期間中の記録表の更新で並ばれた・追い越された | — | 839（cci 408、csq 341、csc 90） |
| 球（ssp・scu・hsp4〜6、`spheres/RESULTS.md`） | 152（5・93・39・8・7） | 220（13・162・25・8・12） |

- 円の 2,908 件の内訳：ccq 476、crc（1×0.1〜1×0.8 の長方形）1,404、cci 255、csq 244、crt 167、cxd 110、cpt 78、chx 66、cpd 45、csc 39、ほかの正多角形 24。
- 期間中に新たに上回ったサイズは、円で約 690 件（終了時の 2,908 + 839 − 開始時の 3,056）。
  ただし、記録表が更新されて追い越された配置は「記録を上回る」から外した。そのため、円の件数は開始時より減っている。
- hsp4 の減少（39 → 25）は、11-10 の記録表の更新（新規 305 サイズと値の改善）による。
- 計算の停止は約 23 時間（30 日の約 3 %）。内訳は、コンテナの作り直し 1 回（約 5 時間）、
  アカウントの利用上限による停止 4 回（計約 14 時間）、原因不明の停止 1 回（11-13、約 2 時間）、
  短い再起動 約 25 回（計約 1.5 時間）。詳しくは
  [`EXTENSION_2026-11_notes.md`](EXTENSION_2026-11_notes.md) と `EXTENSION_2026-11_restarts.log`。
- Packomania には何も提出していない。
- 運用スクリプトは `tools/ops/`（`start.sh`・`keep.sh`・`autosync.sh`・`status.sh`・`seeds.sh`・`ops.py`）。

追加したもの:
- `tools/fetch_records.py`：Packomania の記録表を取り直して `circles/records/` を更新する（毎日、自動）。変化は
  `circles/records/UPDATES.log` に残る。表の値が下がっていたら古い値を残す（記録は悪くならない）。取り直した表で
  追い越された配置は `circles/RESULTS.md`・`spheres/RESULTS.md` で「記録を上回った」数に入れず、別掲する。
- 探索の範囲：正五角形・十五角形・十六角形・正六角形の未更新サイズ、円を円に・正方形に詰める大きな N
  （cci 〜5000、csq 〜6000）、球・立方体の大きな N（ssp 〜1000、scu 〜1920）。研磨のみで上回ったサイズも探索の対象に戻した。
- 11/2 の取り直しで正六角形（chx）の表が更新されていた（サイズが 177 件増え、N=4 の値が 0.375015 から 0.366025 に下がっていた。
  N=4 は表の誤りと見て古い値を使っている）。

この週に足した方法:
- `tools/target_sizes.py`：記録の密度が前後のサイズより低い（弱そうな）サイズに絞る。`tools/campaign.py --jobs-file` は
  走らせたままジョブの範囲を変えられる。記録を上回ったサイズは以後の訪問から外し、未更新のサイズだけを探す
- `circpack` に半円・四分円・直角二等辺三角形・長方形（`--k -1000-1000a`）を追加。`exact_verify.py` も有理数だけで判定する


### 2026-12-02〜2027-01-01：年末までの再延長

利用者の指示で同じ探索を 2027-01-01 00:20 UTC まで続けた。

| | 一ヶ月の終了時（12-02） | 年末（01-01） |
|---|---|---|
| 円：記録を上回る（`circles/RESULTS.md`） | 2,908 | 2,368 |
| 円：記録表の更新で並ばれた・追い越された（累計） | 839 | 1,710 |
| 球（ssp・scu・hsp4〜6、`spheres/RESULTS.md`）：記録を上回る | 220（13・162・25・8・12） | 188（18・145・24・1・0） |
| 球：並ばれた・追い越された（累計） | 78 | 161 |

- 件数が減っているのは、Packomania の表が期間中に何度も更新され、多くの配置が追い越されたため
  （更新の履歴は `circles/records/UPDATES.log`）。
- 円の 2,368 件の内訳：crc（長方形）1,426、cci 283、csq 278、coc 161、chx 69、crt 65、csc 23、cpt 14、ccq 13、cxd 12、ほかの正多角形 24。
- 期間中に新しく表の対象になった（上回った、または並ばれた）サイズは円で 331、球で 51。
  円の 331 のうち 241 は coc・chx の表に後から追加されたサイズ（うち 52 は追加前から配置を持っていた）。
  残り 90 は、12-02 の表にすでにあったサイズ。
- 計算の停止は合計約 124 時間（30 日の約 17 %）。大きいものは 12-13〜12-16 の約 63 時間、12-29 の約 13 時間、
  12-02 の約 10 時間（再開前後）、12-23〜24 の約 10 時間。詳しくは `EXTENSION_2026-11_restarts.log`。
- すべて有理数だけの厳密判定で検証済み。Packomania には何も提出していない。
