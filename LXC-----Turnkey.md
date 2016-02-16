        
Начальная установка контейнера Turnkey в LXC

```
cd /etc/lxc
wget https://github.com/turnkeylinux-apps/lxc/raw/master/overlay/etc/lxc/bridge.conf
wget https://github.com/turnkeylinux-apps/lxc/raw/master/overlay/etc/lxc/common.conf
```

В файле `/etc/lxc/bridge.conf` удалить строчку `lxc.network.name = eth0`	


```
cd /usr/share/lxc/templates
wget https://raw.githubusercontent.com/turnkeylinux-apps/lxc/master/overlay/usr/share/lxc/templates/lxc-turnkey
chmod +x lxc-turnkey
```

В файле `/usr/share/lxc/templates/lxc-turnkey` после строк

```
    # set the hostname
    cat <<EOF > ${rootfs}/etc/hostname
${name}
EOF
```

добавить строки

```
    # set dns server
    cat <<EOF > ${rootfs}/etc/resolv.conf
nameserver 8.8.8.8
EOF
```

Далее выполнить команды

```
cd /etc/apt/trusted.gpg.d
wget -O turnkey.gpg https://github.com/turnkeylinux/turnkey-keyring/raw/master/turnkey-release-keyring.gpg

cd /usr/share/lxc/config
wget https://raw.githubusercontent.com/turnkeylinux-apps/lxc/master/overlay/usr/share/lxc/config/turnkey.common.conf

cd /root
cat > /root/inithooks.conf <<EOF
	export ROOT_PASS=secretrootpass
	export DB_PASS=secretmysqlpass
	export APP_PASS=secretadminwppass
	export APP_EMAIL=admin@example.com
	export APP_DOMAIN=www.example.com
	export HUB_APIKEY=SKIP
	export SEC_UPDATES=FORCE
EOF

lxc-create -i /etc/lxc/bridge.conf -n fileserver -t turnkey -- fileserver -i /root/inithooks.conf
lxc-start -d -n fileserver
lxc-attach -n fileserver
apt-get dist-upgrade
```