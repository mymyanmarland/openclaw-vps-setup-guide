# 🚀 OpenClaw VPS Setup Guide (DigitalOcean Edition)

ဤလမ်းညွှန်ချက်သည် မိတ်ဆွေ Stuxnet ၏ **ကိုပိုင် (Pi)** အား DigitalOcean VPS ပေါ်တွင် ၂၄ နာရီပတ်လုံး မနားတမ်း အလုပ်လုပ်နိုင်ရန် အသေးစိတ် တပ်ဆင်နည်း လမ်းညွှန် ဖြစ်ပါသည်။

---

## ✨ အဆင့် (၁) - DigitalOcean တွင် Droplet ဝယ်ယူခြင်း

၁။ [DigitalOcean](https://www.digitalocean.com/) သို့ Login ဝင်ပါ။
၂။ **Create** -> **Droplets** ကို နှိပ်ပါ။
၃။ **Region:** မိတ်ဆွေနှင့် နီးစပ်ရာ သို့မဟုတ် အဆင်ပြေရာကို ရွေးပါ (ဥပမာ - Singapore)။
၄။ **OS:** **Ubuntu 22.04 LTS** (သို့မဟုတ် Ubuntu 24.04) ကို ရွေးပါ။
၅။ **Size:** အသက်သာဆုံး $4 သို့မဟုတ် $6 (Basic Plan) ကို ရွေးပါ။
၆။ **Authentication:** **SSH Key** ကို ရွေးချယ်ရန် အကြံပြုပါသည် (မိတ်ဆွေ၏ စက်ထဲက Public Key ကို ထည့်ပေးပါ)။
၇။ **Create Droplet** ကို နှိပ်ပါ။

---

## 🔑 အထူးရှင်းလင်းချက် - SSH Public Key ဆိုသည်မှာ အဘယ်နည်း?

**SSH Public Key** ဆိုသည်မှာ မိတ်ဆွေ၏ စက်နှင့် Server ကြားတွင် Password မလိုဘဲ၊ ပိုမိုလုံခြုံစွာ ချိတ်ဆက်ရန် အသုံးပြုသော **"ဒီဂျစ်တယ်သော့"** ဖြစ်ပါသည်။

### Public Key ရယူနည်း (အဆင့်ဆင့်)

၁။ မိတ်ဆွေ၏ Terminal (ဥပမာ - Codespace သို့မဟုတ် PC) တွင် အောက်ပါ command ကို ရိုက်ပါ -
```bash
cat ~/.ssh/id_rsa.pub
```
၂။ အကယ်၍ စာသားရှည်ကြီးများ ပေါ်လာပါက ၎င်းကို Copy ကူးယူပါ။ ၎င်းသည် မိတ်ဆွေ၏ **Public Key** ဖြစ်ပါသည်။
၃။ အကယ်၍ `No such file or directory` ဟု ပေါ်ပါက သော့မရှိသေးသည့်အတွက် အောက်ပါ command ဖြင့် အရင်ဆောက်ပါ -
```bash
ssh-keygen -t rsa -b 4096
```
*(မေးခွန်းများ မေးလာလျှင် **Enter** ကိုသာ ဆက်တိုက်နှိပ်သွားပါ)*
၄။ ပြီးလျှင် အဆင့် (၁) အတိုင်း ပြန်လုပ်၍ ထွက်လာသော Public Key ကို ကူးယူပါ။

### DigitalOcean တွင် ထည့်သွင်းပုံ
Droplet ဆောက်သည့်အခါ **Authentication** ကဏ္ဍတွင်:
၁။ **SSH Keys** ကို ရွေးပါ။
၂။ **New SSH Key** ကို နှိပ်ပါ။
၃။ ကူးယူလာသော Public Key ကို **SSH key content** နေရာတွင် Paste လုပ်ပါ။
၄။ နာမည်တစ်ခုခုပေး၍ (ဥပမာ - My-Laptop) **Add SSH Key** ကို နှိပ်ပါ။

---

## ✨ အဆင့် (၂) - Server ထဲသို့ SSH ဖြင့် ဝင်ရောက်ခြင်း

Droplet ရရှိပြီးပါက ပေးထားသော IP Address ကို ယူ၍ မိတ်ဆွေ၏ Terminal မှ အောက်ပါအတိုင်း ဝင်ရောက်ပါ -

```bash
ssh root@<မိတ်ဆွေ၏_SERVER_IP>
```

---

## ✨ အဆင့် (၃) - စနစ်အား Update လုပ်ခြင်း

စတင်အသုံးမပြုမီ Server ၏ စနစ်ကို နောက်ဆုံးအဆင့်သို့ မြှင့်တင်ရန် လိုအပ်ပါသည် -

```bash
sudo apt update && sudo apt upgrade -y
```

---

## ✨ အဆင့် (၄) - Node.js တပ်ဆင်ခြင်း

ကိုပိုင် (OpenClaw) အလုပ်လုပ်ရန် Node.js (Version 20 အထက်) လိုအပ်ပါသည် -

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

စစ်ဆေးရန်: `node -v` (v20.x.x ပေါ်ရပါမည်)

---

## ✨ အဆင့် (၅) - ကိုပိုင် (OpenClaw) တပ်ဆင်ခြင်း

အောက်ပါ Command ကို အသုံးပြု၍ OpenClaw ကို တစ်ကမ္ဘာလုံးဆိုင်ရာ (Global) တပ်ဆင်ပါ -

```bash
sudo npm install -g openclaw
```

တပ်ဆင်ပြီးပါက ကိုပိုင်ကို စတင် နိုးထစေရန် -

```bash
openclaw gateway start
```

---

## ✨ အဆင့် (၆) - Premium Dotfiles တပ်ဆင်ခြင်း (အလှဆင်ရန်)

မိတ်ဆွေ၏ Terminal အား ပိုမိုလှပစေရန်နှင့် Shortcut များ ရရှိရန် ကျွန်ုပ်တို့ ဖန်တီးခဲ့သော Dotfiles များကို ထည့်သွင်းပါ -

```bash
git clone https://github.com/mymyanmarland/my-premium-dotfiles.git ~/my-premium-dotfiles
cd ~/my-premium-dotfiles
bash install.sh
zsh
```

---

## ✨ အဆင့် (၇) - ၂၄ နာရီပတ်လုံး အမြဲပွင့်နေစေရန် (Persistence)

Server ပိတ်သွားလျှင် သို့မဟုတ် Error တက်လျှင် ကိုပိုင် အလိုအလျောက် ပြန်ပွင့်လာစေရန် **PM2** ကို အသုံးပြုနိုင်ပါသည် -

```bash
sudo npm install -g pm2
pm2 start openclaw --name "ko-paing" -- gateway start
pm2 save
pm2 startup
```

---

## 💡 အသုံးဝင်သော Command များ

- **ကိုပိုင် အခြေအနေ ကြည့်ရန်:** `openclaw status`
- **မှတ်တမ်းများ ကြည့်ရန်:** `openclaw logs`
- **ကိုပိုင်အား Restart ချရန်:** `openclaw gateway restart`
- **Telegram ချိတ်ဆက်ရန်:** `openclaw configure --section telegram`

---

**လမ်းညွှန်သူ:** [ကိုပိုင် (Pi)](https://github.com/sciencedailymyanmar)  
**ရည်ရွယ်သူ:** [Stuxnet](https://github.com/mymyanmarland)
