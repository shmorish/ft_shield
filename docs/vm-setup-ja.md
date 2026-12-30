# ft_shield 評価用 VM セットアップ（VirtualBox）完全手順

評価は「root を持つ OS 上の **VM 内**」で行うのが要件（`eval-ja.md` の Preliminaries）。
ここでは VirtualBox で評価環境を一から作る手順を、詰まりどころ込みで全部書く。

ゴールの形:
- VM 内の Debian で `make` → `sudo ./ft_shield` が動く
- **別マシン（評価者）から `nc <VMのIP> 4242`** で繋がる
- **VM 再起動後も自動起動**して繋がる（永続化の確認）

---

## 0. 最初に決めること：CPU アーキテクチャ（最重要・ここで詰まる）

VirtualBox は基本 **ホスト CPU と同じ命令セットのゲスト**しか実用的に動かせない。
ISO はこれで決まるので、まずホストの種類を確認する。

```bash
uname -m          # arm64 → Apple Silicon / x86_64 → Intel
```

| ホスト | 選ぶ ISO | 備考 |
|--------|----------|------|
| **Intel Mac / Intel PC**（42 キャンパスの iMac はこれ） | Debian **amd64** | VirtualBox の標準・鉄板。これが本命 |
| **Apple Silicon (M1〜)** | Debian **arm64** | VirtualBox で x86(amd64) ゲストは実用にならない。arm64 ゲストにするか、評価は Intel 機でやる |

> バイナリ `ft_shield` は `.gitignore` 済みで **git にコミットしていない**。評価者は clone 後に **VM 内で `make`** してビルドする。手元にある `ft_shield` は `Mach-O arm64`（macOS 用）で **Linux では一切動かない**ので、転送しても使わない。だからゲストの arch にビルドが合っていればよい。

**迷ったら Intel Mac + Debian amd64。** 評価が 42 キャンパスの iMac（Intel）上で行われるなら、自分の開発機が M シリーズでも、評価機に合わせて **amd64** を使う。

---

## 1. ISO を落とす

### 本命：Debian 12 (bookworm) netinst

systemd 系。`install.c` の systemd 分岐（`/run/systemd/system` あり）で動く。

- amd64: `https://www.debian.org/distrib/` →「小さいインストールイメージ」→ `debian-12.x.x-amd64-netinst.iso`
- arm64: 同ページの arm64 netinst

ミラー直リンク例（版番号は最新に読み替え）:
```
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/
https://cdimage.debian.org/debian-cd/current/arm64/iso-cd/
```

### 任意：Debian 7 (wheezy) ← SysV init の実演をしたい時だけ

`install.c` の SysV 分岐（`/etc/init.d` + `update-rc.d`）を見せたいボーナス用途。
必須ではない。**評価本番は Debian 12 だけで完結する。**
wheezy はアーカイブから（amd64 のみ現実的）:
```
https://cdimage.debian.org/cdimage/archive/7.11.0/amd64/iso-cd/debian-7.11.0-amd64-netinst.iso
```
古くてネットワーク設定も面倒なので、やるなら予備 VM として別に用意する。
**詳細は末尾の「附録A: Debian 7 (wheezy) 詳細手順」を参照。**

---

## 2. VirtualBox で VM を作る

New で作成。設定値は以下で十分（軽い daemon なので低スペックで可）。

| 項目 | 値 | 理由 |
|------|-----|------|
| Type / Version | Linux / **Debian (64-bit)** | amd64 なら 64-bit。arm64 ゲストは arm 版 VirtualBox 側の表記に従う |
| Memory | **2048 MB**（最低 1024） | netinst とビルドに十分 |
| CPU | 2 コア | 速くなる程度 |
| Disk | **12〜20 GB**（可変） | OS + 開発ツールで足りる |
| EFI | **無効**（Legacy BIOS） | Debian netinst を素直に入れるなら BIOS が楽 |
| Network | **後述（最重要）** | ここが一番詰まる |

作成後、Settings → Storage → 光学ドライブに落とした **ISO をマウント**してから起動。

---

## 3. ネットワーク設定（評価が成否を分ける所）

要件は「**別マシンから `nc <ip> 4242`**」。VM の 4242 に外から届く構成が要る。
用途別に 2 択。上から試す。

### 方式A（推奨）: ブリッジアダプター（Bridged Adapter）

VM が LAN に直接生え、`192.168.x.x` 等の **LAN IP** を持つ。評価者はその IP に直接繋ぐ。

- Settings → Network → Adapter 1 → **Attached to: Bridged Adapter**
- Name: 実際にネットに繋がっている NIC（Wi‑Fi なら `en0` 系、有線なら該当 IF）を選ぶ
- VM 内で IP 確認（`eval-ja.md` 参照）:
  ```bash
  ip -4 addr show | grep inet        # 127.0.0.1 以外が <VMのIP>
  hostname -I
  ```
- 評価者マシン（同じ LAN）から:
  ```bash
  nc <VMのIP> 4242
  ```

> キャンパス Wi‑Fi はクライアント間通信を遮断する事がある。その場合は方式Bへ。

### 方式B（代替）: NAT + ポートフォワーディング

ブリッジが使えない / IP が取れない時。ホスト経由で中継する。

- Settings → Network → Adapter 1 → **Attached to: NAT** → **Port Forwarding** で 1 行追加:

  | Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
  |------|----------|---------|-----------|----------|-----------|
  | ftshield | TCP | （空 or 0.0.0.0） | 4242 | （空） | 4242 |

- 同じホスト上から確認: `nc 127.0.0.1 4242`
- **別マシンから**繋ぐなら、評価者は **ホストの IP** に繋ぐ（Host IP を `0.0.0.0` にしてホストの FW を許可）:
  ```bash
  nc <ホストのLAN IP> 4242
  ```
  ※ `shell` コマンドは 4242 へ**新規接続**して root シェルを得る方式（README 参照）。
  NAT でも同じ 4242 を転送していれば成立するが、挙動が怪しければ方式A（ブリッジ）が確実。

### 方式C（補助）: ホストオンリー

ホスト ↔ VM だけで検証したい時（評価者 = 自分のホスト）。Adapter 2 に Host-Only を足すと、
LAN に出つつホストから直接 VM IP を叩ける。単体確認用。

**評価本番はブリッジ（方式A）が一番ハマりにくい。**

---

## 4. Debian インストール時の選択（省略して時短）

netinst のインストーラで:

- 言語/地域/キーボード: 任意
- ネットワーク: DHCP 自動で可
- **root パスワード: 設定する**（評価は root で動かす。空にして sudo のみも可だが root 設定が素直）
- 一般ユーザ: 作る（ログイン名がそのまま `ft_shield` 起動時の表示に出るので、自分の 42 ログイン名にしておくと分かりやすい）
- パーティション: ガイド付き・ディスク全体で可
- **tasksel（ソフトウェアの選択）**: デスクトップは**全部外す**。残すのは:
  - ✔ **SSH server**（source 転送・操作が楽になる）
  - ✔ **standard system utilities**
  - デスクトップ環境は不要（起動が速くなる）

---

## 5. ゲストに入れるパッケージ

インストール後、root で:

```bash
su -                       # もしくは sudo -i
apt update
apt install -y build-essential make git net-tools iproute2 netcat-openbsd curl
# build-essential: gcc/cc + make（ビルド必須）
# net-tools: netstat（古い環境向けの代替）
# iproute2:  ss / ip（ポート確認・IP確認）
# netcat-openbsd: nc（ローカル確認用）
```

一般ユーザに sudo を付けるなら:
```bash
apt install -y sudo
usermod -aG sudo <あなたのユーザ>
# 反映には再ログイン
```

---

## 6. ソースを VM に入れる

楽な順。

1. **git clone（推奨）**: VM からそのまま
   ```bash
   git clone <リポジトリURL> ft_shield && cd ft_shield
   ```
2. **scp**（SSH server を入れた場合）: ホストから
   ```bash
   scp -r ./ft_shield <user>@<VMのIP>:~/
   ```
3. 共有フォルダ（VirtualBox Shared Folders）は **Guest Additions のビルドが要って逆に詰まる**ので非推奨。

> 注意: バイナリ `ft_shield` は git に入っていない（`.gitignore` 済み）。clone には含まれないので、VM 内で必ず `make`。手元の arm64 Mach-O を転送しても Linux で動かない。

---

## 7. ビルドと起動（VM 内）

```bash
cd ~/ft_shield
make                       # credentials.h 自動生成 → ビルド
# パスワードを変えるなら: make fclean && make PASSWORD=mysecret

# 起動前: 4242 が LISTEN していないことを見せる
sudo ss -ltnp | grep 4242 || echo "4242 not listening (OK)"

sudo ./ft_shield           # ログイン名が出て即終了すればOK

# 起動後: LISTEN になっている
sudo ss -ltnp | grep 4242
```

`eval-ja.md` の各コマンドがそのまま使える。

---

## 8. スナップショットを取る（強く推奨）

ft_shield は `/bin/ft_shield` に自己複製し、init/systemd に自動起動を仕込み、root シェルを配る。
**クリーン状態と「導入済み状態」でスナップショットを取っておく**と:

- 永続化（再起動）テストをやり直せる
- 評価後に綺麗な状態へ戻せる
- インストーラ挙動を何度も再現できる

VirtualBox: VM 選択 → Snapshots → Take。
推奨タイミング:
1. OS 入れてパッケージ入れた直後（= クリーン基準）
2. `make` 直後（起動はまだ）

永続化テストは、起動 → `sudo reboot` → 再ログインで `ss -ltnp | grep 4242` が LISTEN、を確認する（スナップショットとは別に実機再起動が必要）。

---

## 9. 最終チェックリスト

- [ ] `uname -m` とホスト arch が一致する ISO を選んだ（Intel→amd64 / Apple Silicon→arm64 か Intel機でやる）
- [ ] Debian 12 netinst、デスクトップ無し、SSH server 入り
- [ ] `build-essential make git iproute2 net-tools netcat-openbsd` 導入済み
- [ ] ネットワークは Bridged（ダメなら NAT+4242 転送）
- [ ] VM 内で `ip -4 addr` の IP を控えた
- [ ] VM 内で `make` 成功（バイナリは git 未追跡。clone 後に必ずビルド）
- [ ] 別マシンから `nc <VMのIP> 4242` で Keycode プロンプト
- [ ] `sudo reboot` 後も 4242 が LISTEN（永続化 OK）
- [ ] クリーン/導入済みのスナップショットを取った

---

## 附録A: Debian 7 (wheezy) 詳細手順

目的は `install.c` の **SysV init 分岐**（`/run/systemd/system` が無い → `/etc/init.d/ft_shield` +
`update-rc.d`）を実機で見せること。必須ではなくボーナス実演用。wheezy は EOL でアーカイブ送りなので、
**ミラーと apt が最大の詰まりどころ**。以下の順でやれば通る。

### A-1. VM 作成（wheezy 向けの差分）

セクション2と同じだが以下に注意:

- Type/Version: **Debian (64-bit)**
- **EFI は必ず無効**（Legacy BIOS）。wheezy は EFI だと素直に入らない
- Network アダプタタイプ: 既定の **Intel PRO/1000 (82540EM)** のまま（wheezy にドライバがある）。
  virtio-net は避ける
- メモリ 1024MB / ディスク 10GB で十分

ISO:
```
https://cdimage.debian.org/cdimage/archive/7.11.0/amd64/iso-cd/debian-7.11.0-amd64-netinst.iso
```

### A-2. インストール時（ミラーで止まる問題）

netinst はインストール中にミラー（`ftp.debian.org` 等）へ取りに行くが、wheezy は
**アーカイブへ移動済みで既定ミラーが死んでいる**。止まったら:

- 「ネットワークミラーを使うか？」で **No（使わない）** を選び、CD だけで最小構成を入れる
- tasksel では **SSH server** と **standard system utilities** だけにチェック（デスクトップ無し）
- root パスワードは設定、ユーザは 42 ログイン名で作成

これで CD 内のパッケージだけで最小 OS が入る。足りない物は次の A-3 で入れる。

### A-3. apt をアーカイブに向け直す（インストール後・root で）

wheezy のパッケージは `archive.debian.org` にしか無い。`/etc/apt/sources.list` を総入れ替え:

```bash
cat > /etc/apt/sources.list <<'EOF'
deb http://archive.debian.org/debian wheezy main
deb http://archive.debian.org/debian-security wheezy/updates main
EOF
```

リリースが期限切れなので `Valid-Until` 検証を無効化しないと update が失敗する:

```bash
echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99no-check-valid
apt-get update
```

> それでも鍵・認証で蹴られる場合は、個々の install に `--force-yes` を付ける:
> `apt-get -y --force-yes install <pkg>`

### A-4. ツール導入（wheezy はパッケージ名が今と違う）

```bash
apt-get update
apt-get -y --force-yes install build-essential make gcc git netcat iproute net-tools
# build-essential/make/gcc: ビルド
# netcat: ローカル確認の nc（wheezy は netcat-openbsd ではなく netcat）
# iproute:  ss コマンド（iproute2 ではなく iproute という名前）
# net-tools: ifconfig / netstat（wheezy では標準で入っている事が多い）
```

ポート確認・IP 確認は wheezy では古い書式が確実:

```bash
ifconfig | grep "inet addr"      # IP。eth0 の inet addr が <VMのIP>
hostname -I                       # スペース区切りで IP
netstat -ltnp | grep 4242         # LISTEN 確認（ss が無ければこちら）
```

### A-5. ソース転送・ビルド・起動

セクション6〜7と同じ。git が古くて clone でコケる事があるので、
その場合は SSH server 経由の **scp** でホストから丸ごと送るのが早い:

```bash
# ホスト側から
scp -r ./ft_shield <user>@<VMのIP>:~/
```

VM 内:
```bash
cd ~/ft_shield
make
sudo ./ft_shield
netstat -ltnp | grep 4242          # 起動後 LISTEN
```

### A-6. SysV 永続化の確認（wheezy ならではの見せ場）

systemd ではなく SysV で登録される事を確認:

```bash
ls -l /etc/init.d/ft_shield        # init スクリプトが置かれている
ls -l /etc/rc*.d/ | grep ft_shield # update-rc.d で各ランレベルにリンク
service ft_shield status           # LSB init 経由で status
sudo reboot
# 再ログイン後
netstat -ltnp | grep 4242          # 自動起動で再 LISTEN なら永続化OK
```

### A-7. wheezy での詰まりどころまとめ

| 症状 | 原因 | 対処 |
|------|------|------|
| インストールがミラー取得で止まる | 既定ミラーが EOL で死亡 | ミラー「使わない」で CD のみインストール |
| `apt-get update` が Valid-Until で失敗 | リリース期限切れ | `Check-Valid-Until "false"` を設定（A-3） |
| install が認証で蹴られる | アーカイブ鍵の期限切れ | `--force-yes` を付ける |
| `ss` が無い | パッケージ名が `iproute` | `apt-get install iproute` / もしくは `netstat` 使用 |
| `ip addr` が無い/古い | iproute が古い | `ifconfig` / `hostname -I` を使う |
| EFI で起動しない | wheezy は EFI 非対応寄り | VM 設定で EFI 無効（Legacy BIOS） |
