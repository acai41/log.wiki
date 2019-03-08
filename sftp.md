1.sftp -o StrictHostKeyChecking=no scuser@172.17.130.52
root@cn-v-hz-isp:/usr/local/src# sftp -o StrictHostKeyChecking=no scuser@172.17.130.52
scuser@172.17.130.52's password: 
2.输入密码
Connected to 172.17.130.52.
sftp>
3.lcd /www/
4.lls
5.put /www/code.tar.gz /home/scuser/
Uploading /www/code.tar.gz to /home/scuser/code.tar.gz
/www/code.tar.gz                                                                                                                                             100%  231MB  53.4MB/s   00:04
