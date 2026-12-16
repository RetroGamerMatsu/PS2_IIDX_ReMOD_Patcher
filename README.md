# PS2_IIDX_ReMOD_Patcher
このパッチはClaude Codeを用いて作られています  
実機（OPL）でプレイする場合はISOに直接パッチを当てる必要があります

PS2版IIDXで17 SIRIUS以降の機能を使えるようにするパッチです  
PCSX2,OPLでの動作を確認済

## 現在の対応状況
12 HAPPY SKY   
13 DistorteD  
14 GOLD  
15 DJ TROOPERS  
16 EMPRESS + PREMIUM BEST

11以前の作品も対応予定です（8th以前、特に5th以前の作品はできる範囲でやります）   
US版は未定です

## 追加機能

### ASSIST EASY（23 copula）
ゲージの減少がEASYゲージと同じなうえ、クリアボーダーが60%になります   
DistorteD以前は専用のランプとクリアフォルダーが追加されます〔ただし内部的にはNO CLEARの扱いなのでパッチを外すとPLAY（未クリア）として扱われます（再びパッチを当てるとASSISTクリア扱いに戻ります）〕

### EX-HARD (19 Lincle)
HARDよりもゲージの減少が激しくなるオプションです  
専用のランプ・クリアフォルダ実装済み  
内部的にはHARDクリアの扱いなのでパッチを外すとHARDクリアとして扱われます（再びパッチを当てるとEX-HARDクリア扱いに戻ります）

### LIFT（17 SIRIUS）
判定幅を上下に動かすことができます （SUDDEN+と併用可能）  
PS2の作品はレーンカバーが1つしか指定できないのでSUDDEN+と同じものがカバーとなりますが、可能であれば別々に設定できるようにする予定です 

### R-RANDOM（22 PENDUAL）
レーンの順序はそのままに、一定数配置をずらすオプションです

### DJLEVEL VIEW (34 ZINRAI)
選曲画面でLEVELの数字の横にプレイした曲のランクが表示されます

### 詳細オプション（20 tricoro）
選曲画面のオプションでSELECTボタンを押すと呼びだすことができます   
さまざまな補助機能を使うことができます

#### FAST/SLOW（17 SIRIUS）
判定が黄GREAT以下のときのタイミングのズレを表示します   
リザルト画面でのFAST/SLOWの数（20 tricoro）も実装されています

#### 判定タイミング調整（20 tricoro）
ADJUSTMENT TIMINGとは設定が共通です

#### 判定タイミング自動調整（29 CastHour）
プレイ中のFAST/SLOWの比重によってタイミングを自動で調整します

#### 判定タイミング分割表示（30 RESIDENT）
FAST/SLOWの判定表示をターンテーブルと鍵盤のレーンで分割します   
（ターンテーブル側はS-FAST/S-SLOWと表示されます）

#### ハイスピード種類（20 tricoro）
FLOATING HI-SPEED（FHS）とCLASSIC HI-SPEED（CHS）を選択することができます   
CHSはtricoro以降の0.25刻みの表記に変更されています

#### 表示エリア固定（34 ZINRAI）
プレイ中にSUDDEN+,HIDDEN+またはLIFTが動かなくなります   
この状態でハイスピード設定がFHSの場合、STARTボタンを素早く2回押すことで曲の途中で緑数字が変わっても元の数値に戻すことができます

#### 表示エリア常時表示（34 ZINRAI）
白数字と緑数字をSTARTボタンが押されていなくても常時表示します
