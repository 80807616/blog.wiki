git的安装和配置

（1）使用yum源安装git

`yum install git`

（2）创建git用户并设置密码

`#useradd --home /home/git git`
`#passwd git`
`//注意这里要设置一个密码，建议不要不设密码，网上很多资料都不设密码`


（3）创建一个git仓库，验证git是否可用

    在使用git之前，要设置git的两个全局变量，设置方式为：

        `# git config --global user.name "dylan"`
        `# git config --global user.email "ustc.dylan@email.com"`

    设置git仓库目录的权限

        `# su - git`                          //切换到git用户
        `$ chmod -R 755 /home/git`            //修改目录的权限

    创建并初始化一个repository

        `$ mkdir /home/git/repo`   //假设要创建的repository放在/home/git/repo目录下
        `$ cd /home/git/repo`
        `$ mkdir test_repo``
        `$ cd test_repo`
        `$ git init --bare`


    测试新创建的repository是否可用

        `su - test` (test为另外一个user或者exit，使用root用户)
        `$ cd /home/test`
        `$ mkdir repos`
        `$ cd repos`
        `$ git clone /home/git/repo/test_repo`

    如果显示" Initialized empty Git repository in /home/git/repo/test_repo/.git/",则说明成功的clone了一个local repository。之后就可以在此repository下进行开发了，比如，添加一个readme.txt文件。

        `$ cd test_repo`
        `$ vim readme.txt (创建一个文件)`
        `$ git add . (注意后面有一个[.])`
        `$ git commit -a`
        `$ git push origin master`

     注意：如果此时报错，最大的原因是test_repo的refs和objects目录的权限不够，执行如下操作即可（git server端的repository下的这两个目录）。

   `$ chmod -R 777 refs/`
   `$ chmod -R 777 objects/`