### 介绍

Gitlab 是一个提供代码托管、提交审核和问题跟踪的代码管理平台。对于软件工程质量管理非常重要。

### 安装 Gitlab

#### Linux 64 bit

1. $ chmod 755 bitnami-gitlab-7.5.3-0-linux-x64-installer.run
2. $ sudo ./bitnami-gitlab-7.5.3-0-linux-x64-installer.run
3. 设置web访问端口号，如8080

#### Linux 32 bit

* [How to install a 32 bit stack in a 64 bit operating system?](https://wiki.bitnami.com/Native_Installers_Quick_Start_Guide#How_to_install_a_32_bit_stack_in_a_64_bit_operating_system.3f)

### 配置邮箱（smtp）

#### 复制smtp_setting.rb文件
    $ cp /path/to/gitlab/apps/gitlab/htdocs/config/initializers/smtp_settings.rb.sample /path/to/gitlab/apps/gitlab/htdocs/config/initializers/smtp_settings.rb
#### 修改smtp_settings.rb的参数

163：

    if Rails.env.production?
      Gitlab::Application.config.action_mailer.delivery_method = :smtp
      ActionMailer::Base.smtp_settings = {
        address: "smtp.163.com",
        port: 25,
        user_name: "wpgitlab",
        password: "123456",
        domain: "163.com",
        authentication: :plain,
        enable_starttls_auto: true
      }
    end


腾讯企业邮箱：

    if Rails.env.production?
      Gitlab::Application.config.action_mailer.delivery_method = :smtp
      ActionMailer::Base.smtp_settings = {
        address: "smtp.exmail.qq.com",
        port: 25,
        user_name: "wangpeng@scnee.com",
        password: "123456",
        domain: "smtp.qq.com",
        authentication: :plain,
        enable_starttls_auto: true,
      }
    end

#### 修改gitlab.yml

* 修改/path/to/gitlab/apps/gitlab/htdocs/config/gitlab.yml为自己的邮箱用户名

163：

    ## Email settings
    # Email address used in the "From" field in mails sent by GitLab
    email_from: wpgit@163.com

    ## Email settings
    # Email address used in the "From" field in mails sent by GitLab
    email_from: wangpeng@scnee.com

#### start/stop gitlab?

    $ cd installdir
    $ ./ctlscript.sh start

#### 重启gitlab

    $ sudo /opt/bitnami/ctlscript.sh restart gitlab_sidekiq
    $ sudo /opt/bitnami/ctlscript.sh restart apache

#### 注意事项

* 不需要修改 config/environments/production.rb，网上的其他文章说要修改这个文件可能是针对老版本的，gitlab7.0不需要修改这个文件（已测试）。

### 第一次登陆

1. you need to install firefox 浏览器，来获得最佳效果。
2. 将你的邮箱地址告诉gitlab管理员，他会为你创建账户。
3. 当收到gitlab账户确认信后，点击邮件中的'Click here to set your password'。浏览器会打开一个新网页。将新网页的网址中127.0.0.1:6666修改为192.168.1.6:6666。并刷新页面。
4. 输入你的新密码，然后就可以使用了。

### 使用

关于怎么使用详见[[Git使用流程|Git使用流程]]

### 第一次如何提交代码?

* git config --global user.name "Your full name"
* git config --global user.email "user@example.com"
* git checkout master
* git remote add origin git@YOUR_HOSTNAME:test/test.git
* git push -u origin master

### 集成 GitLab CI
* GitLab CI will be accessible at "http://\<hostname_gitlab_server\>:\<apache_port\>/gitlabci"
