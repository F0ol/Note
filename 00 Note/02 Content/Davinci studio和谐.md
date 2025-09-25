tag: #davinci

# perl脚本注入和谐达芬奇

经过测试，目前只在18版本有效；

`````bash
sudo perl -pi -e 's/\x00\x85\xc0\x74\x7b\xe8/\x00\x85\xc0\xEB\x7b\xe8/g' /opt/resolve/bin/resolve
`````