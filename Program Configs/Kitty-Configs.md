
میخوام terminal لینوکس که ubuntu هست رو زیبا بکنم و رون و زیبا باشه باید چه کاری انجام بدم

برای اینکه ترمینال Ubuntu هم زیبا باشد و هم سریع، پیشنهاد من این است که یک محیط توسعه مدرن با ابزارهای زیر بسازی:

پیشنهاد من

**Zsh + Oh My Zsh + Starship + Kitty**

این ترکیب ظاهر حرفه‌ای، سرعت مناسب، پیشنهاد خودکار دستورات و نمایش وضعیت Git را فراهم می‌کند.

## **۱. ابزارهایی که نصب می‌کنیم**

![Kitty terminal - one dark theme [~/.config/kitty/kitty.conf] · GitHub](https://images.openai.com/static-rsc-4/5B_4d48mIB8ANMU3RLaLDIKagvTLs2BPXUzyxwSkvgZYrHkyzJLpZpq48s2b3QZ-aAjJVK8DX7I-wWZcFzXHNcGUgj0jVYwhiSx2QbYoMF9Xa-eXavJzM3IDkHS7N66_KYUn00vqNdu1Ydp3mHg_8DjmwcG6KGndYg6t9t0mm9A?purpose=inline)

**Kitty**

شبیه‌ساز ترمینال سریع با پشتیبانی از GPU، فونت و تنظیمات ظاهری.

![GitHub - nivv/operator-theme: Theme for ZSH and oh-my-zsh · GitHub](https://images.openai.com/static-rsc-4/iLChZvHE2JDHCmAF_yLyYJ-84XtJZu8GalVsfdV-PnGwg_PO6l-n-sksNB00KaY2Sq5ouKhTV4sJOCKT6_xPrO16mRdTfHpT11_SA-4k5ocBOkytOXej8q1t9FZKrhgTzGYX6sjo0HU6U4NHip_wZ7eo-Duhijroy2BVOPT0_OU?purpose=inline)

**Zsh + Oh My Zsh**

Shell قدرتمند با افزونه‌ها و تکمیل دستورات.

![Presets | Starship](https://images.openai.com/static-rsc-4/yWXjTLTLooHmYso8IpdFWGp3LFwp0q5gDikmik-01r4zjToKi70GmSqpF-La7UcEetzv86F_O4usQy5VUV-CtdkAp-yl028jxvjXWEOB43uvM9Gn0IKKE0OqNHpXhvTq0Fw6kB5rrM5WlnNJ8xTetUpeevCb9pIp5Ntbng0iaK0?purpose=inline)

**Starship**

نمایش مسیر، Git، نسخه PHP، Rust، Node و اطلاعات محیط پروژه.

![How To Add Auto-Suggestion And Syntax Highlighting in MacOS/Linux Terminal | by Kevin Jonathan Harnanta | Mac O’Clock | Medium](https://images.openai.com/static-rsc-4/IRbVQfcr6G1WnK4qHjvxS1QqOooiWF9ev-TMRIqUXHTpyLXCkx6-Fov29CGRg7dHwjTfEVGVY0-eKQ84isionmkYJL99KCObuVs0PkI1ywwZbpDJ26EAbDXzOQ20c7yy9CpG60_pYu1sbDicWoPRQgtH8dW2GcnoCd8xpdSaXYM?purpose=inline)

**Autosuggestions + Syntax Highlighting**

پیشنهاد دستورهای قبلی و تشخیص دستورات معتبر با رنگ‌بندی.

## **۲. نصب ابزارهای اولیه**

ابتدا این دستورات را اجرا کن:

```
sudo apt update

sudo apt install -y \
  zsh \
  git \
  curl \
  wget \
  unzip \
  fontconfig
```

## **۳. نصب Oh My Zsh**

```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

اگر پرسید Shell پیش‌فرض تغییر کند، تأیید کن.

## **۴. نصب افزونه‌های کاربردی**

این دو افزونه واقعاً ارزش نصب دارند:

```
sudo apt install -y zsh-autosuggestions zsh-syntax-highlighting
```

حالا فایل تنظیمات Zsh را باز کن:

```
nano ~/.zshrc
```

در انتهای فایل این موارد را اضافه کن:

```
# Autosuggestions
source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh

# Syntax Highlighting (must be last)
source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

نتیجه:

- وقتی دستوری را قبلاً اجرا کرده باشی، پیشنهاد آن را می‌بینی.
    
- دستورات معتبر و نامعتبر با رنگ‌های متفاوت نمایش داده می‌شوند.
    
- با کلید جهت راست می‌توانی پیشنهاد را تکمیل کنی.
    

## **۵. نصب Starship**

این ابزار مسئول طراحی Prompt ترمینال است.

```
curl -sS https://starship.rs/install.sh | sh
```

سپس:

```
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
```

برای اعمال تنظیمات:

```
source ~/.zshrc
```

## **۶. نصب فونت**

پیشنهاد من JetBrains Mono است:

```
sudo apt install -y fonts-jetbrains-mono
```

در تنظیمات ترمینال Ubuntu وارد بخش Preferences شو و فونت را روی `JetBrains Mono` قرار بده.

## **۷. نصب Kitty**

اگر می‌خواهی از ترمینال پیشرفته‌تری استفاده کنی:

```
sudo apt install -y kitty
```

برای اجرای آن:

```
kitty
```

فعلاً GNOME Terminal را حذف نکن؛ ابتدا Kitty را امتحان کن.

## **۸. شخصی‌سازی ظاهر Starship**

برای داشتن یک Prompt تمیز و حرفه‌ای:

```
mkdir -p ~/.config
nano ~/.config/starship.toml
```

این تنظیمات را قرار بده:

`add_newline = true format = """ $username\ $hostname\ $directory\ $git_branch\ $git_status\ $fill\ $cmd_duration\ $line_break\ $character""" [username] show_always = true style_user = "bold cyan" format = "[$user]($style) " [hostname] ssh_only = true format = "on [$hostname](bold yellow) " [directory] style = "bold blue" truncation_length = 3 truncate_to_repo = true [git_branch] symbol = " " style = "bold purple" [git_status] style = "bold red" [cmd_duration] min_time = 1000 format = "took [$duration](bold yellow) " [character] success_symbol = "[❯](bold green)" error_symbol = "[❯](bold red)" [fill] symbol = " "`

**نکته مهم:** در فایل `~/.zshrc` ترتیب این سه بخش را رعایت کن:

```
eval "$(starship init zsh)"

source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh

source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

Syntax Highlighting باید آخرین افزونه باشد.

## **نتیجه‌ای که می‌خواهیم به آن برسیم**

![How are folks using starship? Share your setup! ✨ · starship starship · Discussion #1107 · GitHub](https://images.openai.com/static-rsc-4/vPGseGgwRhg2rnS0RDXIbjInjwvSVjhIg5X47TVMQV0B1qsV7cfstAV7IPxcdDryZrTCkSCseh4wdg1gBOXlK3pnxJoI0pyPdpzE098bzvJE_c_a_T8aFmAhE7xjQJhk81ueP3wYXJgUtQ3cTiklxQYaM4xokhX4wro5qwHD0Eg?purpose=inline)

![Kitty terminal - one dark theme [~/.config/kitty/kitty.conf] · GitHub](https://images.openai.com/static-rsc-4/5B_4d48mIB8ANMU3RLaLDIKagvTLs2BPXUzyxwSkvgZYrHkyzJLpZpq48s2b3QZ-aAjJVK8DX7I-wWZcFzXHNcGUgj0jVYwhiSx2QbYoMF9Xa-eXavJzM3IDkHS7N66_KYUn00vqNdu1Ydp3mHg_8DjmwcG6KGndYg6t9t0mm9A?purpose=inline)

![How To Add Auto-Suggestion And Syntax Highlighting in MacOS/Linux Terminal | by Kevin Jonathan Harnanta | Mac O’Clock | Medium](https://images.openai.com/static-rsc-4/IRbVQfcr6G1WnK4qHjvxS1QqOooiWF9ev-TMRIqUXHTpyLXCkx6-Fov29CGRg7dHwjTfEVGVY0-eKQ84isionmkYJL99KCObuVs0PkI1ywwZbpDJ26EAbDXzOQ20c7yy9CpG60_pYu1sbDicWoPRQgtH8dW2GcnoCd8xpdSaXYM?purpose=inline)

## **۹. تست نهایی**

```
echo $SHELL
zsh --version
starship --version
```

اگر Shell هنوز Zsh نیست:

```
chsh -s "$(which zsh)"
```

سپس یک‌بار از حساب Ubuntu خارج شو و دوباره وارد شو.

## **پیشنهاد نهایی من**

برای محیط توسعه Laravel، Rust، Docker و Git، همین ترکیب را نگه دار. ابزارهای دیگری هم هستند که ارزش اضافه کردن دارند:

|ابزار|کاربرد|
|---|---|
|`eza`|جایگزین مدرن ls|
|`bat`|نمایش بهتر فایل‌ها|
|`fzf`|جستجوی تعاملی فایل و تاریخچه|
|`zoxide`|جابه‌جایی سریع بین پوشه‌ها|
|`btop`|مانیتورینگ منابع سیستم|

این‌ها را در مرحله بعد نصب می‌کنیم تا ترمینالت علاوه بر زیبایی، واقعاً ابزار قدرتمندی برای توسعه نرم‌افزار باشد.

**هدف این است که ترمینال سبک بماند؛ نه اینکه صرفاً با ده‌ها افزونه سنگین و انیمیشن زیبا به نظر برسد.**

birokh ~ took 9s ❯ source ~/.zshrc birokh ~ ❯ eval "$(starship init zsh)" birokh ~ ❯ source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh birokh ~ ❯ source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh birokh ~ ❯ من این دستورات رو زدم کار درستی کردم؟

بله، دستورات را درست اجرا کردی و خطای مشخصی هم در خروجی دیده نمی‌شود. اما یک نکته مهم وجود دارد:

**این دستورات را دستی اجرا کردی؛ باید در فایل تنظیمات ذخیره شوند تا با هر بار باز کردن ترمینال به‌صورت خودکار اجرا شوند.**

### **۱. فایل** `~/.zshrc` **را باز کن**

```
nano ~/.zshrc
```

این سه خط را در انتهای فایل قرار بده:

```
# Starship Prompt
eval "$(starship init zsh)"

# Autosuggestions
source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh

# Syntax Highlighting
source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

دقت کن این دستورات فقط یک بار در فایل باشند.

### **۲. تنظیمات را اعمال کن**

```
source ~/.zshrc
```

### **۳. مطمئن شو همه‌چیز نصب شده**

```
command -v starship
command -v zsh
ls /usr/share/zsh-autosuggestions/
ls /usr/share/zsh-syntax-highlighting/
```

### **۴. تست واقعی**

1. ترمینال را ببند و دوباره باز کن.
    
2. شروع به تایپ یک دستور قبلی مثل `docker` کن.
    
3. باید پیشنهاد دستور را به رنگ کم‌رنگ ببینی.
    
4. یک دستور اشتباه مثل `abcxyz` تایپ کن تا عملکرد Syntax Highlighting را ببینی.
    

**یک نکته:** اجرای مجدد `eval "$(starship init zsh)"` در ترمینال لازم نیست؛ چون با `source ~/.zshrc` اجرا می‌شود.

بعد از این مرحله می‌توانیم سراغ `fzf`، `zoxide`، `eza` و `bat` برویم تا گردش کار ترمینالت واقعاً سریع‌تر شود.

برو مرحله بعد و تمام کن تنظیمات و زیبایی رو

بریم سراغ تکمیل محیط توسعه. هدف ما ساخت یک ترمینال حرفه‌ای برای کار با **Laravel، Rust، Docker، Git و Node.js** است؛ با ظاهر Dark، فونت مناسب، پیشنهاد دستورات، جستجوی سریع و ابزارهای کاربردی.

یک نکته: قرار نیست صرفاً ظاهر ترمینال را شلوغ کنیم. تنظیمات را طوری انجام می‌دهیم که سبک، سریع و قابل نگهداری باشد.

## **مرحله ۱. نصب ابزارهای تکمیلی**

این دستور را اجرا کن:

```
sudo apt update

sudo apt install -y \
  fzf \
  zoxide \
  bat \
  eza \
  btop \
  fastfetch \
  fonts-jetbrains-mono
```

کاربرد ابزارها:

|ابزار|کاربرد|
|---|---|
|`fzf`|جستجوی سریع فایل‌ها و دستورات قبلی|
|`zoxide`|رفتن سریع به پوشه‌های پرتکرار|
|`bat`|نمایش فایل‌ها با Syntax Highlighting|
|`eza`|نمایش حرفه‌ای فایل‌ها و پوشه‌ها|
|`btop`|مانیتورینگ CPU، RAM و Process|
|`fastfetch`|نمایش اطلاعات سیستم|

**نکته Ubuntu:** در بعضی نسخه‌ها نام اجرایی `bat` برابر `batcat` است. در تنظیمات این موضوع را مدیریت می‌کنیم.

## **مرحله ۲. تنظیم Alias و قابلیت‌های Zsh**

فایل تنظیمات را باز کن:

```
nano ~/.zshrc
```

در انتهای فایل، بعد از تنظیمات قبلی، این بخش را اضافه کن:

این تنظیمات را اضافه کن:

```
# ----------------------------------
# History
# ----------------------------------

HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000

setopt HIST_IGNORE_ALL_DUPS
setopt HIST_SAVE_NO_DUPS
setopt HIST_REDUCE_BLANKS
setopt SHARE_HISTORY
setopt AUTO_CD
setopt INTERACTIVE_COMMENTS

# ----------------------------------
# Zoxide
# ----------------------------------

eval "$(zoxide init zsh)"

# ----------------------------------
# FZF
# ----------------------------------

[ -f /usr/share/doc/fzf/examples/key-bindings.zsh ] && \
  source /usr/share/doc/fzf/examples/key-bindings.zsh

[ -f /usr/share/doc/fzf/examples/completion.zsh ] && \
  source /usr/share/doc/fzf/examples/completion.zsh

# ----------------------------------
# Aliases
# ----------------------------------

alias ls='eza --icons=auto'
alias ll='eza -lah --icons=auto --group-directories-first'
alias la='eza -a --icons=auto'
alias tree='eza --tree --icons=auto'

alias ..='cd ..'
alias ...='cd ../..'

alias cls='clear'
alias ports='ss -tulnp'
alias myip='curl -s https://api.ipify.org'

alias update='sudo apt update && sudo apt upgrade -y'
alias sysinfo='fastfetch'
alias monitor='btop'

# Docker
alias dps='docker ps'
alias dpa='docker ps -a'
alias dimg='docker images'
alias dc='docker compose'

# Git
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git log --oneline --graph --decorate'

# ----------------------------------
# Bat
# ----------------------------------

if command -v batcat >/dev/null 2>&1; then
    alias bat='batcat'
elif command -v bat >/dev/null 2>&1; then
    alias bat='bat'
fi

# ----------------------------------
# Better completion
# ----------------------------------

autoload -Uz compinit
compinit
```

حالا:

```
source ~/.zshrc
```

## **مرحله ۳. نصب و تنظیم Kitty**

```
sudo apt install -y kitty
```

برای تنظیمات ظاهری:

```
mkdir -p ~/.config/kitty
nano ~/.config/kitty/kitty.conf
```

این تنظیمات را قرار بده:

`# Font font_family JetBrains Mono bold_font auto italic_font auto font_size 11.5 # Window background #111318 foreground #d8dee9 cursor #f5c2e7 cursor_text_color #111318 selection_background #45475a selection_foreground #ffffff # Colors color0 #181825 color1 #f38ba8 color2 #a6e3a1 color3 #f9e2af color4 #89b4fa color5 #cba6f7 color6 #94e2d5 color7 #bac2de color8 #585b70 color9 #f38ba8 color10 #a6e3a1 color11 #f9e2af color12 #89b4fa color13 #cba6f7 color14 #94e2d5 color15 #a6adc8 # Appearance window_padding_width 8 background_opacity 0.97 hide_window_decorations no confirm_os_window_close 0 # Performance scrollback_lines 10000 enable_audio_bell no repaint_delay 8 input_delay 3 sync_to_monitor yes`

```
# Font font_family JetBrains Mono bold_font auto italic_font auto font_size 11.5 # Window background #111318 foreground #d8dee9 cursor #f5c2e7 cursor_text_color #111318 selection_background #45475a selection_foreground #ffffff # Colors color0 #181825 color1 #f38ba8 color2 #a6e3a1 color3 #f9e2af color4 #89b4fa color5 #cba6f7 color6 #94e2d5 color7 #bac2de color8 #585b70 color9 #f38ba8 color10 #a6e3a1 color11 #f9e2af color12 #89b4fa color13 #cba6f7 color14 #94e2d5 color15 #a6adc8 # Appearance window_padding_width 8 background_opacity 0.97 hide_window_decorations no confirm_os_window_close 0 # Performance scrollback_lines 10000 enable_audio_bell no repaint_delay 8 input_delay 3 sync_to_monitor yes
```
برای اجرا:

```
kitty
```

![- YouTube](https://images.openai.com/static-rsc-4/pkfusUGGiuSH3aTZKCZpu9GHh8j4HSDIhjGCHFyGMiTYf1RrBsUyOcewxiqb0Qj0qVov_dLc4o93nj8zC2kRC3qTORTz4lHAlWQ4RXHiK8x8yGMT2Q9QgfZudRev4RdokhuU7VRpaLjEjW-1-i_C7eciV6DVJa1TfE9eFaEISzg?purpose=inline)

![Kitty Terminal Emulator: How to Install, Configure, and Use It](https://images.openai.com/static-rsc-4/0xP780armeioBINmqk_MVaLDCwRlVgDIyY3mtOH7H49guaqDO1Sn95s8PNREJUM38k3n1HRpyl85-WAaxmHnCmRRlot9vzZLL1A0dYY39fgOWKxRSu26uiDFB9orSKVm_WOBKWAyJt4---x7cbewMW9MbCdAHD12Tvt7ig3-DJA?purpose=inline)

![How to set up a modern terminal for developers - Ironeko](https://images.openai.com/static-rsc-4/kJpV0khA5LL5KeEQD6UomN21ktzc8FPcfA9Njnfa3NoVQcPP5o62vl4LSvi1B6AD4EhwdYuPtuBD81Hm7N0qWQSe3goWjSCTbXGl-ahfovLu6OfusiUaZCTdmjWHRvyGHCYPJV0IK7BZjDx0YbK6VpYLOYyiaq5tsi2W2zQ6z8M?purpose=inline)

## **مرحله ۴. تکمیل Starship برای برنامه‌نویسی**

فایل تنظیمات را باز کن:

```
nano ~/.config/starship.toml
```

محتوای قبلی را با این نسخه جایگزین کن:

`add_newline = true command_timeout = 1000 format = """ $username$directory$git_branch$git_status $php$rust$nodejs$docker_context $character""" [username] show_always = true style_user = "bold cyan" format = "[$user]($style) " [directory] style = "bold blue" truncation_length = 3 truncate_to_repo = true read_only = " " [git_branch] symbol = "git:" style = "bold purple" format = "[$symbol$branch]($style) " [git_status] style = "bold red" [php] symbol = "PHP " format = "[$symbol$version]($style) " style = "bold blue" [rust] symbol = "Rust " format = "[$symbol$version]($style) " style = "bold red" [nodejs] symbol = "Node " format = "[$symbol$version]($style) " style = "bold green" [docker_context] symbol = "Docker " format = "[$symbol$context]($style) " style = "bold cyan" [character] success_symbol = "[❯](bold green)" error_symbol = "[❯](bold red)" [cmd_duration] min_time = 1000 format = "took [$duration](bold yellow) "`

این تنظیمات باعث می‌شوند وقتی وارد پروژه Laravel یا Rust می‌شوی، اطلاعات نسخه زبان و وضعیت Git را در Prompt ببینی.

## **مرحله ۵. تنظیم نهایی Zsh**

یک نکته مهم: اگر Oh My Zsh را نصب کرده‌ای، خودش سیستم تکمیل دستورات را راه‌اندازی می‌کند؛ بنابراین نیازی به اجرای مجدد `compinit` نیست.

در فایل `.zshrc` ترتیب تنظیمات باید این‌طور باشد:

1. تنظیمات Oh My Zsh
    
2. تنظیمات History
    
3. Zoxide و FZF
    
4. Aliasها
    
5. Starship
    
6. Autosuggestions
    
7. Syntax Highlighting
    

## **مرحله ۶. تست همه امکانات**

ترمینال را ببند و Kitty را باز کن.

این دستورات را اجرا کن:

```
fastfetch
```

```
btop
```

```
eza -lah
```

```
zoxide query -l
```

```
fzf
```

برای جستجوی پوشه‌های قبلی:

```
z <نام پوشه>
```

برای جستجوی تعاملی تاریخچه دستورات:

```
Ctrl + R
```

## **نمای نهایی محیط توسعه**

![Arch Linux with Hyprland is very good | Dinesh Pandiyan](https://images.openai.com/static-rsc-4/nLr-GrxzM1capRHw_gUw9WAzuK3H0Z2ok82jArcW3_hvGrO3PIYrGr32XambTcn_Mj7HQ2Q4jrr3TsZq_MLGdRocJ0TrRZ38vLee6gO0tjEpIuKdYNEDI5KcXxawZbCd8_2xL10EiA1B4EmR2XPgv7hsUA_WymtZ3BjeUz6nb74?purpose=inline)

![Make tmux Pretty and Usable - Ham Vocke](https://images.openai.com/static-rsc-4/GXSbEy8mWUSqV2qVbYd455US5Si4BVxEt3SWVnCBn9BuT7EHQ6qqpmS922iFbslm2X7TFOlVFncnUkzUTJnM7ajkRv1YaQjZNyDFYimKB06yGJgaWdvJgsjKUge_fOvC601q_F5pTYZHFg7s_XBuCOiqOgqT5RXkqtLC3ikcC18?purpose=inline)

![Presets | Starship](https://images.openai.com/static-rsc-4/yWXjTLTLooHmYso8IpdFWGp3LFwp0q5gDikmik-01r4zjToKi70GmSqpF-La7UcEetzv86F_O4usQy5VUV-CtdkAp-yl028jxvjXWEOB43uvM9Gn0IKKE0OqNHpXhvTq0Fw6kB5rrM5WlnNJ8xTetUpeevCb9pIp5Ntbng0iaK0?purpose=inline)

## **چک‌لیست نهایی**

**پیشرفت راه‌اندازی**

# **0****/****10**

نصب Zsh و Oh My Zsh

نصب Starship

فعال‌سازی Autosuggestions

فعال‌سازی Syntax Highlighting

نصب FZF و Zoxide

نصب Eza و Bat

نصب Btop و Fastfetch

نصب و تنظیم Kitty

تنظیم فونت JetBrains Mono

تنظیم Git و زبان‌های برنامه‌نویسی در Prompt

**توصیه آخر:** بعد از این تنظیمات دیگر افزونه‌های ظاهری بیشتری نصب نکن. محیط توسعه خوب باید سریع و قابل پیش‌بینی باشد، نه پر از ابزارهای غیرضروری.

اگر در هر مرحله دستور نصب با خطا مواجه شد، خروجی خطا را بفرست تا دقیق رفعش کنیم.

در kitty نمیشه paste کرد چرا؟

در Kitty میانبر Paste با ترمینال Ubuntu ممکن است متفاوت باشد.

### **میانبرهای اصلی Kitty**

|عملکرد|میانبر|
|---|---|
|Paste|`Ctrl + Shift + V`|
|Copy|`Ctrl + Shift + C`|
|Paste از کلیپ‌بورد|`Ctrl + Shift + V`|
|باز کردن تب جدید|`Ctrl + Shift + T`|
|بستن پنجره|`Ctrl + Shift + W`|

### **اگر همچنان Paste کار نکرد**

ابتدا با این دستور فایل تنظیمات Kitty را باز کن:

```
nano ~/.config/kitty/kitty.conf
```

این تنظیمات را در انتهای فایل اضافه کن:

`map ctrl+shift+v paste_from_clipboard map ctrl+shift+c copy_to_clipboard`

سپس Kitty را ببند و دوباره باز کن.

### **تست کلیپ‌بورد**

در یک ترمینال دیگر متنی کپی کن و در Kitty با `Ctrl + Shift + V` بچسبان.

اگر باز هم کار نکرد، این دستور را اجرا کن:

```
echo $XDG_SESSION_TYPE
```

خروجی آن را بفرست (`wayland` یا `x11`) تا مشکل را دقیق‌تر بررسی کنیم.

❯ ls  Desktop  docker-lab 󰉍 Downloads 󰉏 Pictures  snap  Untitled.pdf  display-panel-extension 󰲂 Documents 󱍙 Music  Public  Templates  Videos birokh ~ آیکون ها درست نمایش داده نمی شوند

مشکل از خود `eza` نیست؛ فونتی که الان Kitty استفاده می‌کند احتمالاً تمام آیکون‌های موردنیاز را ندارد.

برای نمایش صحیح آیکون‌های `eza` و Starship بهتر است از **Nerd Font** استفاده کنیم. پیشنهاد من JetBrainsMono Nerd Font است.

## **۱. نصب فونت Nerd Font**

این دستورات را اجرا کن:

```
mkdir -p ~/.local/share/fonts

cd /tmp

wget -O JetBrainsMono.zip \
https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip

unzip -o JetBrainsMono.zip -d ~/.local/share/fonts/JetBrainsMono

fc-cache -fv
```

## **۲. تنظیم فونت Kitty**

فایل تنظیمات را باز کن:

```
nano ~/.config/kitty/kitty.conf
```

این خطوط را پیدا کن:

`font_family JetBrains Mono bold_font auto italic_font auto`

با این موارد جایگزین کن:

`font_family JetBrainsMono Nerd Font bold_font auto italic_font auto`

## **۳. راه‌اندازی مجدد Kitty**

Kitty را کاملاً ببند و دوباره باز کن.

## **۴. تست آیکون‌ها**

```
eza --icons=always -lah
```

و برای تست فونت:

```
echo "        󰉍  󰆍    "
```

![Icons and NerdFonts in your terminal | C:\Marlow](https://images.openai.com/static-rsc-4/2rAw8hRftv78Rzdpwup6UX8avK_0IOL_nW4zCfBNgquEjZlELPnm_chusR5Am6djmaA98G9BRe4xpykGu_DlmmtlEkhk8BrQqxqib23DrGNPcnxDkw1-UBlvE4WNUDS4MrMfxV89-anX1HCXGq_g86TK1hZs8H_ym1_NTBGXHQw?purpose=inline)

نتیجه مورد انتظار

باید آیکون پوشه‌ها، فایل‌ها، Git و ابزارهای توسعه بدون مربع خالی یا علامت سؤال نمایش داده شوند.

**نکته:** Nerd Font را برای Kitty تنظیم کن؛ نیازی نیست فونت پیش‌فرض کل Ubuntu را تغییر بدهی.

الان kittty رو به چه دردی میخوره؟

Kitty در واقع یک **Terminal Emulator** است؛ یعنی محیطی گرافیکی که دستورات Shell مثل Bash و Zsh را در آن اجرا می‌کنی.

احتمالاً سؤال اصلی‌ات این است که چرا باید از Kitty استفاده کنی، وقتی Ubuntu خودش GNOME Terminal دارد؟

## **تفاوت Kitty با GNOME Terminal**

![The Linux command line for beginners - Ubuntu Desktop documentation](https://images.openai.com/static-rsc-4/TWruKNqYQumj6tFWCGD_KsTWJyjrJlhNxj9ugRN_86MnKsTNHpwk_DmgDaFGfFdUMB09yzXjoM7V1EqXSg-gi7b0a0e20tcA7JJMf1HDDOnd_EGOZ2LpaQT2sZOi4_d-5_-9TjPD4fbow_PAhALicZpBjXxKB3Epdblzp6q1G0U?purpose=inline)

**GNOME Terminal**

ترمینال پیش‌فرض Ubuntu

![Kitty terminal - one dark theme [~/.config/kitty/kitty.conf] · GitHub](https://images.openai.com/static-rsc-4/5B_4d48mIB8ANMU3RLaLDIKagvTLs2BPXUzyxwSkvgZYrHkyzJLpZpq48s2b3QZ-aAjJVK8DX7I-wWZcFzXHNcGUgj0jVYwhiSx2QbYoMF9Xa-eXavJzM3IDkHS7N66_KYUn00vqNdu1Ydp3mHg_8DjmwcG6KGndYg6t9t0mm9A?purpose=inline)

**Kitty**

ترمینال مستقل و قابل شخصی‌سازی

|قابلیت|GNOME Terminal|Kitty|
|---|---|---|
|اجرای Zsh و Bash|بله|بله|
|فونت Nerd Font|بله|بله|
|شخصی‌سازی|خوب|بسیار گسترده|
|GPU Rendering|خیر|بله|
|نمایش تصویر داخل ترمینال|محدود|بله|
|تقسیم پنجره داخلی|محدود|بله|
|تنظیمات پیشرفته|متوسط|گسترده|

## **برای برنامه‌نویسی چه کاربردی دارد؟**

مثلاً می‌توانی چند محیط کاری را هم‌زمان در Kitty داشته باشی:

![Kitty Terminal Emulator: How to Install, Configure, and Use It](https://images.openai.com/static-rsc-4/0xP780armeioBINmqk_MVaLDCwRlVgDIyY3mtOH7H49guaqDO1Sn95s8PNREJUM38k3n1HRpyl85-WAaxmHnCmRRlot9vzZLL1A0dYY39fgOWKxRSu26uiDFB9orSKVm_WOBKWAyJt4---x7cbewMW9MbCdAHD12Tvt7ig3-DJA?purpose=inline)

- پنجره اول: اجرای Laravel
    
- پنجره دوم: اجرای Vite
    
- پنجره سوم: دستورات Docker
    
- پنجره چهارم: دستورات Git
    

تقسیم پنجره با این میانبر:

`Ctrl + Shift + Enter`

ساخت Tab جدید:

`Ctrl + Shift + T`

حرکت بین Tabها:

`Ctrl + Shift + Left Ctrl + Shift + Right`

## **یک نکته مهم درباره عملکرد**

Kitty به‌خودی‌خود سرعت اجرای PHP، Rust یا Docker را افزایش نمی‌دهد.

مزیتش در رندرینگ، امکانات ترمینال، مدیریت پنجره‌ها و تجربه کاربری است. سرعت واقعی برنامه‌ها به CPU، RAM، دیسک و ابزارهای توسعه وابسته است.

## **پیشنهاد من**

برای سیستم توسعه‌ات این معماری را نگه دار:

**Kitty**

محیط گرافیکی ترمینال

**Zsh + Oh My Zsh**

Shell و مدیریت دستورات

**Starship**

ظاهر Prompt و اطلاعات پروژه

**Linux Commands**

Docker، PHP، Rust، Git و غیره

**حرف آخر:** Kitty جایگزین GNOME Terminal است، نه جایگزین Zsh. اگر امکانات تقسیم پنجره و شخصی‌سازی را استفاده می‌کنی، ارزش نگه‌داشتن دارد؛ اگر فقط دستورات معمولی اجرا می‌کنی، GNOME Terminal هم کاملاً کافی است.

الان من داخل خود terminal ویژگی های پیشنهاد پرامت و zsh رو ... دارم ولی در kitty هیچ کدوم نیست

مشکل مشخص است: تنظیمات Zsh را در ترمینال قبلی داری، اما Kitty احتمالاً با Shell دیگری مثل Bash اجرا می‌شود یا Zsh را به‌عنوان Shell پیش‌فرض خودش اجرا نمی‌کند.

باید کاری کنیم Kitty دقیقاً از همان Zsh و تنظیمات `~/.zshrc` استفاده کند.

## **مرحله ۱. بررسی Shell در هر دو ترمینال**

در GNOME Terminal و سپس Kitty این دستور را اجرا کن:

```
echo $SHELL
echo $0
```

خروجی مورد انتظار:

`/usr/bin/zsh zsh`

اگر در Kitty خروجی `bash` دیدی، مشکل همین است.

## **مرحله ۲. تنظیم Shell در Kitty**

فایل تنظیمات را باز کن:

```
nano ~/.config/kitty/kitty.conf
```

این خط را اضافه کن:

`shell /usr/bin/zsh`

این دستور باعث می‌شود Kitty هنگام اجرا مستقیماً Zsh را اجرا کند.

## **مرحله ۳. بررسی فایل تنظیمات Zsh**

در Kitty اجرا کن:

```
cat ~/.zshrc
```

باید تنظیمات Starship، Autosuggestions و Syntax Highlighting داخل آن باشند.

اگر نبودند، آن‌ها را اضافه کن:

```
eval "$(starship init zsh)"

source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh

source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

## **مرحله ۴. راه‌اندازی مجدد**

Kitty را کاملاً ببند و دوباره باز کن.

حالا تست کن:

```
echo $ZSH_VERSION
starship --version
```

باید نسخه Zsh و Starship را ببینی.

## **یک نکته مهم**

ساختار صحیح ما این است:

- GNOME Terminal و Kitty هر دو از یک Zsh استفاده کنند.
    
- هر دو تنظیمات یکسان `~/.zshrc` را بخوانند.
    
- فونت و ظاهر Kitty مستقل از GNOME Terminal باشد.
    

**قبل از هر تغییر دیگری، خروجی این دو دستور را از داخل Kitty برایم بفرست:**

```
echo $SHELL
echo $0
```

با همین دو خروجی می‌توانیم علت را دقیق مشخص کنیم.

خب درست شد الان چگونه ظاهر kitty رو تغییر بدم مثلا شبیه مک کنم ایکون بستن و کلا header رو بردارم میشه؟

بله، کاملاً می‌شود. حتی می‌توانیم Kitty را به سبک ترمینال macOS طراحی کنیم؛ با این تفاوت که روی Ubuntu اجرا می‌شود.

پیشنهاد من یک طراحی **Minimal macOS / Catppuccin Mocha** است:

- حذف کامل Header و نوار عنوان
    
- حذف دکمه‌های بستن، کوچک‌سازی و بزرگ‌نمایی
    
- حذف حاشیه پنجره
    
- پس‌زمینه تیره و یکپارچه
    
- گوشه‌های گرد در حد امکانات GNOME
    
- فونت JetBrainsMono Nerd Font
    
- Prompt حرفه‌ای با Starship
    

## **۱. حذف Header و دکمه‌های پنجره**

فایل تنظیمات را باز کن:

```
nano ~/.config/kitty/kitty.conf
```

این خط قبلی را پیدا کن:

`hide_window_decorations no`

و به این تغییر بده:

`hide_window_decorations yes`

این گزینه نوار عنوان و دکمه‌های پنجره را مخفی می‌کند. طبق مستندات Kitty، رفتار دقیق آن به سیستم پنجره و محیط گرافیکی بستگی دارد.

![](https://www.google.com/s2/favicons?domain=https://sw.kovidgoyal.net&sz=32)

kitty+1

## **۲. طراحی یکپارچه و شبیه macOS**

این تنظیمات را در انتهای همان فایل قرار بده:

`# ---------------------------------- # Minimal macOS-like appearance # ---------------------------------- hide_window_decorations yes background #1e1e2e foreground #cdd6f4 background_opacity 1.0 window_padding_width 18 window_margin_width 5 font_family JetBrainsMono Nerd Font font_size 12 cursor_shape beam cursor_blink_interval 0.5 enable_audio_bell no confirm_os_window_close 0 scrollback_lines 10000`

## **۳. ظاهر رنگی Catppuccin Mocha**

این پالت را هم اضافه کن:

`# Catppuccin Mocha color0 #45475a color1 #f38ba8 color2 #a6e3a1 color3 #f9e2af color4 #89b4fa color5 #cba6f7 color6 #94e2d5 color7 #bac2de color8 #585b70 color9 #f38ba8 color10 #a6e3a1 color11 #f9e2af color12 #89b4fa color13 #cba6f7 color14 #94e2d5 color15 #a6adc8`

## **۴. اعمال تغییرات**

Kitty را کاملاً ببند و دوباره باز کن.

برای بستن پنجره بدون دکمه:

`Ctrl + Shift + Q`

برای جابه‌جایی پنجره بدون Header در GNOME معمولاً می‌توانی از این روش استفاده کنی:

`Super + Left Mouse Drag`

## **۵. نتیجه‌ای که باید ببینی**

![/uses ¦ kremalicious](https://images.openai.com/static-rsc-4/J3SP5F_RAYbfPmoIQpSKV6n9-KbYaUTADrOiGyVpfpI8-UhKSU9Ijr7QP2zi7lhX3FuJzDlYKMVCqLFR1A4gUHwcnJtjiZfN1wlsxJGeM753bXviWBMr1kgofTPedqIw0aSVr6Oa0psOJRkMfdn6PwauDRrSjLUkMoIOA-1JGhY?purpose=inline)

![- YouTube](https://images.openai.com/static-rsc-4/pkfusUGGiuSH3aTZKCZpu9GHh8j4HSDIhjGCHFyGMiTYf1RrBsUyOcewxiqb0Qj0qVov_dLc4o93nj8zC2kRC3qTORTz4lHAlWQ4RXHiK8x8yGMT2Q9QgfZudRev4RdokhuU7VRpaLjEjW-1-i_C7eciV6DVJa1TfE9eFaEISzg?purpose=inline)

![Make your MacOS Terminal Beautiful with iTerm2 | Medium](https://images.openai.com/static-rsc-4/XlDl4SAROZxnFtJ732-Pw5z01O5enj57W56bSQe--MBpHQAZ6D6gWEsHIdDLD0uSEh-M8x5AgzVXS88l7V_Ji2wGC24B7w4SuCiuYsVHzecTkAummDl4WKzX4pKWCJ73dzBjVRpWduZTiNnrEmXPIwizX1LzDf2qgEOi43eDh9M?purpose=inline)

**یک تفاوت مهم:** با `hide_window_decorations yes` دکمه‌های macOS (قرمز، زرد و سبز) هم حذف می‌شوند. اگر می‌خواهی دقیقاً همان سه دکمه را در Ubuntu داشته باشی، باید از تنظیمات تم و Window Decorations محیط GNOME استفاده کنیم؛ Kitty به‌تنهایی این سه دکمه macOS را روی لینوکس شبیه‌سازی نمی‌کند.

مستندات رسمی: [Kitty Configuration](https://sw.kovidgoyal.net/kitty/conf/?utm_source=chatgpt.com).

خب درست شد الان چگونه سایز ترمینال رو بالا پایین کنم

در Kitty چند روش برای تغییر اندازه پنجره داری:

### **۱. تغییر اندازه با موس**

چون Header را حذف کردی، از این میانبر استفاده کن:

- `Super + Right Click + Drag` برای تغییر اندازه پنجره (در GNOME).
    
- `Super + Left Click + Drag` برای جابه‌جایی پنجره.
    

### **۲. تغییر اندازه با کیبورد**

در Kitty این میانبرها را می‌توانی تعریف کنی.

فایل تنظیمات را باز کن:

```
nano ~/.config/kitty/kitty.conf
```

این موارد را اضافه کن:

`# Window resizing map ctrl+shift+up resize_window taller 2 map ctrl+shift+down resize_window shorter 2 map ctrl+shift+left resize_window narrower 2 map ctrl+shift+right resize_window wider 2`

حالا تنظیمات را Reload کن:

`Ctrl + Shift + F5`

### **۳. تغییر اندازه فونت**

اگر منظورت بزرگ و کوچک کردن نوشته‌هاست:

|عملکرد|میانبر|
|---|---|
|بزرگ‌تر|`Ctrl + Shift + +`|
|کوچک‌تر|`Ctrl + Shift + -`|
|بازگشت به اندازه اولیه|`Ctrl + Shift + Backspace`|

**تفاوت مهم:** تغییر اندازه پنجره با تغییر اندازه فونت فرق دارد. روش اول فضای پنجره را تغییر می‌دهد؛ روش دوم اندازه نوشته‌ها را.

پنجره کوچیک بزرگ نمیشه با زده ctrl+shift-left اینها هارو مینویسه C , A ....

مشکل این است که میانبرهای جهت‌دار در Kitty به‌درستی به‌عنوان کلیدهای ترکیبی تشخیص داده نمی‌شوند یا تنظیمات قبلی بارگذاری نشده‌اند.

یک نکته: دستور `resize_window` فقط اندازه پنجره Kitty را در شرایطی تغییر می‌دهد که Window Manager اجازه تغییر اندازه را بدهد؛ برای تغییر اندازه پنجره اصلی در GNOME بهتر است از خود GNOME استفاده کنیم.

### **۱. ابتدا تنظیمات قبلی را حذف کن**

```
nano ~/.config/kitty/kitty.conf
```

این چهار خط را حذف کن:

`map ctrl+shift+up resize_window taller 2 map ctrl+shift+down resize_window shorter 2 map ctrl+shift+left resize_window narrower 2 map ctrl+shift+right resize_window wider 2`

### **۲. روش صحیح تغییر اندازه پنجره در Ubuntu**

چون Header را حذف کردی:

- `Super + Right Click + Drag` تغییر اندازه پنجره
    
- `Super + Left Click + Drag` جابه‌جایی پنجره
    

`Super` همان کلید Windows روی کیبورد است.

### **۳. اگر می‌خواهی با کیبورد تغییر اندازه بدهی**

در GNOME می‌توانی از میانبرهای مدیریت پنجره استفاده کنی:

- `Super + Left`: چسباندن پنجره به چپ
    
- `Super + Right`: چسباندن پنجره به راست
    
- `Super + Up`: بزرگ‌کردن پنجره
    
- `Super + Down`: بازگرداندن پنجره از حالت بزرگ‌شده
    

**یک سؤال:** منظورت از تغییر سایز، بزرگ و کوچک کردن کل پنجره Kitty است یا می‌خواهی ارتفاع و عرض فضای ترمینال (تعداد سطر و ستون‌ها) را تغییر بدهی؟

میخوام صفحه رو کش بدم مثلا بزرگ کنم کوچیک کنم

آها، منظورت این است که لبه‌های پنجره Kitty را با موس بگیری و آزادانه بکشانی تا عرض و ارتفاعش تغییر کند.

چون Header را حذف کرده‌ای، در Ubuntu (GNOME) این کار را انجام بده:

### **روش اصلی**

1. کلید `Alt` را نگه دار.
    
2. دکمه راست موس را نگه دار.
    
3. موس را حرکت بده تا اندازه پنجره تغییر کند.
    

![compiz - How can I change the alt+middle-mouse-button resize to alt+right-mouse-button? - Ask Ubuntu](https://images.openai.com/static-rsc-4/vLW1ImmekSQScGnFRqZgCykLkAxePq4w-IuGGySmP4Xu1Ul3-eKVwtPPyd9yOsCYK8rjCLzKOeovC1QNuMxtASBSbpMasJN_lMyQ-vUt8FhvU0531a8ALvqfszrZgRQpGhsnkiCt8BQw0SnANX-j0PXf759Tgi3IjT0OR8cTXSc?purpose=inline)

### **روش جایگزین**

اگر روش بالا کار نکرد:

- `Super + Right Click + Drag`

### **اگر می‌خواهی با گرفتن لبه پنجره تغییر اندازه بدهی**

در تنظیمات Kitty این گزینه را داشته باش:

`hide_window_decorations yes`

اما توجه کن که با حذف دکوراسیون، ممکن است گرفتن لبه‌ها در بعضی نسخه‌های GNOME دشوار شود.

**یک سؤال:** وقتی موس را روی گوشه پایین و راست Kitty می‌بری، نشانگر تغییر اندازه (فلش دوطرفه) ظاهر می‌شود؟


`kitty config`
```

# ==========================================
# KITTY - MODERN MIDNIGHT V3
# High Contrast / Rich Colors
# ==========================================

# Font
font_family JetBrainsMono Nerd Font
bold_font auto
italic_font auto
font_size 12

# Window
hide_window_decorations no
background #111522
foreground #f0f3ff
background_opacity 1.0

window_padding_width 18
window_margin_width 5

remember_window_size yes
initial_window_width 120c
initial_window_height 32c

# Cursor
cursor #b0c8ff
cursor_text_color #111522
cursor_shape beam
cursor_blink_interval 0.5

# Selection
selection_background #52658e
selection_foreground #ffffff

# Scrollback
scrollback_lines 10000
wheel_scroll_multiplier 3.0
touch_scroll_multiplier 2.0

# Misc
enable_audio_bell no
confirm_os_window_close 0
allow_remote_control no

# Performance
repaint_delay 8
input_delay 3
sync_to_monitor yes

# Tab Bar
tab_bar_edge bottom
tab_bar_style powerline
tab_powerline_style round
tab_title_template "{title}"

active_tab_foreground #111522
active_tab_background #b0c8ff
inactive_tab_foreground #d0d9f0
inactive_tab_background #252d43

# URL
url_color #a5c5ff
url_style curly

# Normal Colors
color0  #4b5675
color1  #ff637f
color2  #69e695
color3  #ffd05a
color4  #75a7ff
color5  #c38bff
color6  #50e1d5
color7  #e8edff

# Bright Colors
color8  #8996b8
color9  #ff8298
color10 #8bffad
color11 #ffe18a
color12 #9bc0ff
color13 #d5aaff
color14 #7bfff0
color15 #ffffff

# ==========================================
# END
# ==========================================

```

`.zshrc`
```
eval "$(starship init zsh)"
eval "$(zoxide init zsh)"

alias ls='eza --icons --group-directories-first'
alias ll='eza -lah --icons --group-directories-first'
alias lt='eza --tree --icons'


# ==========================================
# GLOBAL DIRECTORY NAVIGATOR
# ==========================================

function fcd() {
    local root="${1:-/}"
    local selected

    selected=$(
        fdfind \
            --type d \
            --hidden \
            --no-ignore \
            --exclude .git \
            --exclude node_modules \
            --exclude vendor \
            --exclude target \
            --exclude .venv \
            --exclude venv \
            --exclude .cache \
            --exclude __pycache__ \
            --exclude proc \
            --exclude sys \
            --exclude dev \
            --exclude run \
            --exclude tmp \
            . "$root" 2>/dev/null |
        fzf \
            --height=90% \
            --layout=reverse \
            --border=rounded \
            --info=inline \
            --prompt="Directory ❯ " \
            --header="Type to search | Enter: Open | Esc: Cancel" \
            --preview='eza --icons --color=always -la -- {} 2>/dev/null || ls -la --color=always -- {}' \
            --preview-window=right,50%,border-left
    )

    if [[ -n "$selected" ]]; then
        cd -- "$selected"
        zle reset-prompt
    fi
}

# Register Zsh widget
zle -N fcd
bindkey '^G' fcd

# ==========================================
# NAVIGATION SHORTCUTS
# ==========================================

alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'
alias c='clear'

# ==========================================
# GIT CONFIGURATION & ALIASES
# ==========================================

# Status
alias gs='git status -sb'
alias gss='git status'
alias gsw='git status --short'

# Add / Commit
alias ga='git add'
alias gaa='git add --all'
alias gap='git add --patch'
alias gc='git commit'
alias gcm='git commit -m'
alias gca='git commit --amend'
alias gcan='git commit --amend --no-edit'

# Diff
alias gd='git diff'
alias gds='git diff --staged'
alias gdc='git diff --cached'
alias gdh='git diff HEAD'

# Log
alias gl='git log --oneline --decorate -15'
alias gla='git log --oneline --decorate --all --graph'
alias glg='git log --graph --oneline --decorate --all'
alias glast='git log -1 HEAD --stat'

# Branch
alias gb='git branch'
alias gba='git branch -a'
alias gbd='git branch -d'
alias gbD='git branch -D'
alias gbm='git branch -m'

# Checkout / Switch
alias gco='git checkout'
alias gswc='git switch'
alias gswb='git switch -c'

# Merge / Rebase
alias gm='git merge'
alias gma='git merge --abort'
alias gr='git rebase'
alias gri='git rebase -i'
alias gra='git rebase --abort'
alias grc='git rebase --continue'

# Remote
alias grv='git remote -v'
alias gf='git fetch'
alias gfa='git fetch --all --prune'
alias gp='git push'
alias gpl='git pull'
alias gplr='git pull --rebase'

# Push / Pull
alias gpu='git push -u origin HEAD'
alias gpf='git push --force-with-lease'

# Stash
alias gst='git stash'
alias gsta='git stash apply'
alias gstp='git stash pop'
alias gstl='git stash list'
alias gstd='git stash drop'

# Reset / Restore
alias grh='git reset HEAD'
alias grhh='git reset --hard HEAD'
alias grs='git restore'
alias grss='git restore --staged'

# Tags
alias gt='git tag'
alias gta='git tag -a'
alias gtd='git tag -d'

# Cherry-pick
alias gcp='git cherry-pick'
alias gcpa='git cherry-pick --abort'
alias gcpc='git cherry-pick --continue'

# Cleanup
alias gclean='git clean -fd'

# Git configuration
alias gconf='git config --list --show-origin'
alias gignore='git status --ignored --short'
alias gundo='git reset --soft HEAD~1'

# Open repository root
alias groot='cd "$(git rev-parse --show-toplevel)"'

# History configuration
HISTFILE=$HOME/.cache/zsh/history
HISTSIZE=50000
SAVEHIST=50000

setopt APPEND_HISTORY
setopt INC_APPEND_HISTORY
setopt SHARE_HISTORY
setopt HIST_IGNORE_DUPS
setopt HIST_REDUCE_BLANKS

# Autosuggestions
ZSH_AUTOSUGGEST_STRATEGY=(history)
ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE='fg=#666666'

source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```