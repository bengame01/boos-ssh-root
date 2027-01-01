# BOOS SSH Root v1.0.0

Oracle Cloud Ubuntu / AWS EC2 Debian SSH root login setup. Uses the existing SSH public keys; never uploads or requires a private key on the server.

## 一鍵安裝

先用原本的 SSH 帳號登入（Oracle Ubuntu: `ubuntu`；AWS Debian: `admin`），再執行：

```bash
curl -fsSLo boos-ssh.sh https://raw.githubusercontent.com/bengame01/boos-ssh-root/071df9278fbc272aad79c800adc5832a16732f43/install.sh && sudo bash boos-ssh.sh
```

以上網址固定至已發布的程式碼版本。想先檢查內容，可以單獨下載再執行。若已使用 `sudo -i` 而無法自動識別原帳號，請明確指定：

```bash
sudo bash boos-ssh.sh ubuntu
# 或
sudo bash boos-ssh.sh admin
```

## 功能與安全

- 自動識別 `SUDO_USER` 為 ubuntu 或 admin。
- 將原帳號現有 authorized_keys 加入 root，保留 root 原有公鑰。
- Root 只使用公鑰登入：不開放密碼或 keyboard-interactive。
- 備份 SSH 設定及 root 公鑰檔，檢查有效設定後 reload SSH；失敗時嘗試自動回滾。
- 保留原登入帳號、SSH Port、防火牆；不重啟 VPS。
- 適用於使用標準 OpenSSH authorized_keys 及 systemd SSH 服務的 Debian/Ubuntu。特殊 SSH Match/AllowUsers 規則、雲端臨時金鑰、其他作業系統等未保證支援。

**重要：原帳號的所有現有公鑰均會被加入 root 授權。僅在你管理、且所有這些金鑰均可授權 root 的伺服器使用。** 建議限制 SSH 來源 IP，妥善保護私鑰。預先確保有雲端主控台等後備登入方式。

## 驗證與回滾

1. 保留原 SSH 連線，不要登出。
2. 在另一個 SSH 視窗用原私鑰連線，將使用者改為 root，例如 `ssh -i your-key.pem root@SERVER_IP`。
3. 如測試失敗，在原有連線執行安裝程式顯示的 rollback.sh 路徑。回滾會恢復安裝前的 SSH 設定和 root 公鑰，應在其他 SSH 設定變更前執行。

## 測試狀態

v1.0.0 已通過 Bash 語法檢查，尚未在實際 Oracle / AWS VPS 進行完整登入驗證；請先於測試 VPS 使用。
