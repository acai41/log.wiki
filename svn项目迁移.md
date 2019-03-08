svnserve -d -r  /home/svn_subject/mantis 
svn checkout svn://172.17.130.57/is/public/mantis --username coder.jxkj
ps aux|grep svnserve

1.在原svn上 svnadmin dump repos/ > 2414.dump
2.在新svn上 svnadmin load /home/svn_subject < 2414.dump 
这样项目和日志都完整迁移




