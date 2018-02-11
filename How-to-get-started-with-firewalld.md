```/etc/dbus-1/system.d/FirewallD.conf
謎のXML
```

/etc/firewalld
/etc/firewalld/icmptypes
/etc/firewalld/lockdown-whitelist.xml
/etc/firewalld/services
/etc/firewalld/zones
/etc/sysconfig/firewalld

現在の設定
$ sudo firewall-cmd --list-all

すべてのゾーンの一覧を見る
$ sudo firewall-cmd --list-all-zones

※デフォルトゾーンの確認
# firewall-cmd --get-default-zone
public

※デフォルトゾーンの変更
# firewall-cmd --set-default-zone=external
success

※ゾーンのインターフェイスを付け替える
# firewall-cmd --zone=trusted --change-interface=eno1
success

※定義されているサービス一覧 
# firewall-cmd --get-services

※publicのサービス確認
# firewall-cmd --list-service --zone=public 

※サービスを追加する
# firewall-cmd --add-service=http --zone=public

※恒久的にサービスを追加する
# firewall-cmd --add-service=http --zone=public --permanent

※サービスを削除する
# firewall-cmd --remove-service=dhcpv6-client --zone=public


    ※ICMPタイプの一覧表示
    # firewall-cmd --get-icmptypes
    destination-unreachable echo-reply echo-request parameter-problem redirect \
    router-advertisement router-solicitation source-quench time-exceeded 

    ※禁止されているICMPタイプを表示
    # firewall-cmd --list-icmp-blocks --zone=public

    ※禁止されているICMPタイプに追加
    # firewall-cmd --add-icmp-block=echo-request --zone=public

    ※恒久的に禁止されているICMPタイプに追加 
    # firewall-cmd --add-icmp-block=echo-request --zone=public --permanent

    ※禁止されるICMPタイプから削除
    # firewall-cmd --remove-icmp-block=echo-request

    ※恒久的に禁止されるICMPタイプから削除 
    # firewall-cmd --remove-icmp-block=echo-request --permanent

再起動（設定の再読み込み）
# firewall-cmd --reload

※サービス一覧
# ls /usr/lib/firewalld/services/

※ICMPタイプ一覧
# ls /usr/lib/firewalld/icmptypes/