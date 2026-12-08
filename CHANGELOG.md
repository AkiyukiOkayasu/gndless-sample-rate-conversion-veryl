# Changelog

## [0.4.4] - 2026-12-08

### Fixed

- `Halfband103Q1_17` / `Halfband39Q1_17`のpair和を2^16へ正規化し、even相のDCゲインを1にした。量子化誤差による44.1/88.2/176.4 kHzのDCリップルを除去する
- `tools/design_halfband_coefficients.py`で量子化後にpair和を2^16へ再正規化し、full tap列も対称に保つようにした

### Changed

- `HalfbandUpsampler`のDC応答テスト期待値を、正規化後のeven相ゲイン1へ更新した
- DC補正の差分を阻止域が最も良くなるpairへ寄せた。103 tap setは12から13、39 tap setは-7122から-7123へ変更し、103 tap setの阻止域最大は-80.07から-81.76 dBへ改善する

## [0.4.3] - 2026-10-27

### Fixed

- `HalfbandUpsampler`の履歴アドレスを`$clog2(WORD_COUNT)`幅へ広げ、8ch×103tap構成でアドレスが折り返す問題を修正した
- `HalfbandUpsampler`のmodulo前タップ計算を1bit広い中間幅で行い、1ch×103tap構成で切り詰められる問題を修正した

### Added

- `HalfbandUpsampler`の1ch/8ch×103tap testと、`BurstFifo`の最小depth testを追加した

### Changed

- `BurstFifo`の`DEPTH=1`をサポートし、`CHANNELS`/`DEPTH`の下限をdoc commentへ明記した
- `LinearAsrc`の補間差分のheadroom契約をdoc commentへ明記した
- `gndless_fixedpoint` の package をトップレベル import し、`FixedPointValue` / `Q4_23` / `Q1_17` の完全修飾パスを短縮（Veryl 0.20.3 の namespace import 機能を使用）
- `SignedFixedPointFormat` を import し、generic constraint の完全修飾パスを短縮（Veryl 0.20.3-nightly の proto package import 機能を使用）
- `gndless_fixedpoint` の project-scope function (`resize`) を import し、`HalfbandUpsampler` / `LinearAsrc` の完全修飾呼び出しを短縮（Veryl 0.21 の project-scope function import 機能を使用）

### Fixed

- `test_linear_asrc`の期待値を生成SystemVerilog (Verilator) 準拠の系列へ修正。veryl 0.21のnative simulatorはクロックエッジをまたぐNBAの読み出し順に不具合があり、RTLと異なる値を返していた（0.22で修正済み）。重複コメントと`$finish`後の到達しないコードも削除した

## [0.4.2] - 2026-08-08

### Changed

- `LinearAsrc`の入力FIFOを自前RAM実装から`$std::fifo`へ置き換え、BSRAM推論を謳っていたdoc commentを撤去した。16語×27bitの小規模FIFOはGowinでBSRAMへ推論されずFF/LUT実装になるため、登録プリフェッチ+pop_q補正の複雑さだけが残る実態だった。窓の取り込みをpopと同じedgeへ変更し、不要なpop_qを除去した
- `$std::fifo`は既定パラメータ(登録フラグ)で使用し、advanceからFIFO消費への組み合わせパスは1段レジスタで切断した。Fmaxは61.4MHz(要件50.1MHz)を確保する

## [0.4.1] - 2026-08-08

### Changed

- `PhaseIncrementEstimator`の逐次除算の商を四捨五入化し、切り捨てによる定常レートバイアスを除去
- `PhaseIncrementEstimator`の逐次除算で、2のべき乗dividendを保持する全幅shift registerを除去し、remainder/quotientを数学的な必要幅へ縮小。旧実装とのcycle単位等価性をequivalence testで検証
- `BurstFifo`のpayload resetを除去し、`count`/validだけで初期状態を保証

## [0.4.0] - 2026-08-07

### Added

- `HalfbandUpsampler`（複数channelを1個のMACでTDM処理する2x halfband upsampler）を追加。既定係数setは`Halfband103Q1_17`
- `BurstFifo`（2 sample burstを吸収するdepth-2のvalid/ready FIFO）を追加。`HalfbandUpsampler`の2クロックburst出力を間欠的な入力readyの次段へ引き渡すために使う
- 4ch・2段cascade・burst入力(S/MUX相当)・BurstFifo・LinearAsrcのNative Testを追加

### Changed

- `HalfbandUpsampler`のhistoryをFFシフト配列からBSRAM推論対応のinline配列循環バッファ(2コピー)へ変更した。登録アドレス+登録出力を同一always_ffで行いGowinのBSRAM推論に適合させる。SRAM推論のためhistoryはresetを持たず、最初のHISTORY_LENGTH frame分の出力は不定値を含む。MACは同期読み出し(2clk)+積レジスタ(1clk)のレイテンシをprefetchパイプラインで吸収し、1 pair/cycleを維持する
- `LinearAsrc`の線形補間を3段パイプライン化した。乗算パスを分割してFmax 50MHz超を確保し、出力は窓確定から3clk後に現れる。丸め方式は変更なし
- Gowin合成のprocedural for制約(interface配列の定数選択不可)に対応し、modport配列をgenerate assignでplain配列へコピーして使う
- `Veryl.toml`に`clock_type`/`reset_type`を明示し、stdモジュールのリセット極性を利用側(sync_high)と一致させた
- `gndless_fixedpoint`依存を公開済みの0.2.2へ更新

## BREAKING CHANGE

- `ContinuousLinearAsrc`を`LinearAsrc`へ改名し、`FORMAT` genericと`FixedPointValue::<FORMAT>` value interfaceへ移行した。静的`ratio`を内部積算するオープンループ構成の`LinearAsrc`/`CubicLagrangeAsrc`は削除し、非同期経路を一本化した。外部フリーランニングクロック由来の非同期入力を`PhaseIncrementEstimator`+`FractionalPhaseAccumulator`が計測・追従する
- module境界のformatをQ4.23で統一した。`HalfbandUpsampler`のI/OをQ3.24から、`LinearAsrc`の既定をQ2.23から、それぞれQ4.23へ変更。±1.0の信号を±8.0の範囲で扱い、内部演算は境界formatを拡張しない
- `TwoXHalfbandAsrc`、`FourXHalfbandAsrc`を削除し、`HalfbandUpsampler`へ置き換え

## [0.2.0] - 2026-08-02

### Added

- 汎用`PhaseIncrementEstimator`を追加し、sample-rate trackingから連続ASRC用の位相増分を生成可能にした
- `TwoXHalfbandAsrc`（set1、2倍halfband＋連続線形ASRC）を追加。set2候補は20kHz帯域の減衰とスペクトルイメージ成分の抑制が悪化するため既定経路には採用しない

### Changed

- スペクトルイメージ成分の解析説明を明確化

## [0.1.0] - 2026-08-02

- 公開moduleのparam/port doc commentを追加し、説明文の途中改行を整理
- doc commentの句点と体言止めの表記を整理
- doc commentのsummary表記を統一
- 各testのdoc commentを検証目的が分かる表現へ統一

### Changed

- 固定レートASRC benchmarkの入力を48点の固定正弦波vectorへ変更し、`oscillator`依存を削除
- 固定レートASRC benchmarkと解析スクリプトをpackageへ移動
- package名を`asrc`から`sample_rate_conversion`へ変更し、同期型sample-rate converterも収容できる構成へ整理
- ASRC本体を独立packageへ移動
- `FarrowAsrc`を`CubicLagrangeAsrc`へ改名
- 補間、phase accumulator、halfbandを依存packageへ分離
- 補間kernelのdefault nearest ties to even変更に合わせ、cubic統合goldenを更新
- Linear ASRCの起動・窓補充・underflowと4倍HBF経路のburstを示すWavedromを追加
- `SampleRateTracker`の測定開始、`period_valid`、lock獲得を示すWavedromを追加
