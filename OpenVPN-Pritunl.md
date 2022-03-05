[https://docs.pritunl.com/docs/repo](https://docs.pritunl.com/docs/repo)

```
cat > /etc/apt/sources.list.d/pritunl.list << EOF
deb https://repo.pritunl.com/unstable/apt $(lsb_release -cs) main
EOF

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv 7568D9BB55FF9E5287D586017AE645C0CF8E292A
sudo apt-get --assume-yes install apt-transport-https
sudo apt-get update
sudo apt-get install pritunl
sudo pritunl
```
