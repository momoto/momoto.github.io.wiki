/etc/default/grub

* **GRUB_DISTRIBUTOR** メニューエントリーのタイトルを指定する

* **GRUB_DEFAULT** コンピュータの起動時にデフォルトで選択されるメニュー項目。メニュー番号、メニュー名、"saved"などを指定する
* **GRUB_SAVEDEFAULT** 起動メニューで選択したOSをデフォルトのOSとして設定するかどうか、をtrue|falseで指定する。trueを指定する場合、GRUB_DEFAULTにはsavedを指定している必要がある
* **GRUB_HIDDEN_TIMEOUT** メニューを表示する前に入力を待つ秒数を指定する
* **GRUB_HIDDEN_TIMEOUT_QUIET** GRUB_HIDDEN_TIMEOUTのカウントダウンを表示させない（true）か、表示させる（false）かどうかを指定する
* **GRUB_TIMEOUT** 起動メニューを表示する秒数を指定する。0でメニューを表示させずに直ちに起動、-1で無期限にメニューを表示する
* **GRUB_CMDLINE_LINUX** カーネルに対するコマンドラインオプションを指定する
* **GRUB_CMDLINE_LINUX_DEFAULT** カーネルに対するコマンドラインオプションを指定する（リカバリモードのときには使用されず、通常モードの起動時にのみ使用される）
* **GRUB_TERMINAL** 入出力を行う端末デバイスを指定する
* **GRUB_BACKGROUND** 背景画像を指定する

###### 参考

- http://www.gnu.org/software/grub/manual/grub.html
- http://fedoraproject.org/wiki/GRUB_2
- http://opensuse-man-ja.berlios.de/opensuse-html/grub2.html
- http://rionaoki.net/misc/ubuntu/grub-2-basics
- http://www.usupi.org/sysad/202.html