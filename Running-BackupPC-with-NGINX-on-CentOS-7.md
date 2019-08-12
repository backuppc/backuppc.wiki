The Apache web server is a superior platform under heavy load when provided with adequate memory. But NGINX operates with far less memory and is superior at serving static content. (NGINX has no ability to execute dynamic content and depends on separate application servers to execute Common Gateway Interface applications (CGI).) Because of the high memory demands of the BackupPC server when used with the rsyncd protocol, running it on NGINX can provide better memory usage.

# Install NGINX

NGINX is not available as a package in the CentOS repository. Several 3rd parties, including the NGINX team, provide packaged solutions. The repository provided by NGINX will give you the latest features. You can choose either their stable build or the more experimental mainline build by selecting one of two repos. [Detailed instructions for installing NGINX from a repository.](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/#prebuilt_redhat)

# Install fcgiwrap

To run the BackupPC CGI script (an ELF binary), you'll need a suitable application server. fcgiwrap works well for this and is available from the EPEL repo. [Instructions for installing the EPEL repository.](https://fedoraproject.org/wiki/EPEL) Install the fcgiwrap package with yum:

    # yum install fcgiwrap

fcgiwrap is used to run the BackupPC_admin CGI program. It needs no configuration but it needs to be enabled to start at boot by systemd to run as user nginx. In newer versions of systemd this is done by enabling fcgiwrap's systemd template. However, CentOS 7 uses an older systemd for which the enable command doesn't work well with templates, so we must create non-template unit files from the provided template files.

    # cp -p /usr/lib/systemd/system/fcgiwrap@.socket /etc/systemd/system/fcgiwrap@nginx.socket
    # cp -p /usr/lib/systemd/system/fcgiwrap@.service /etc/systemd/system/fcgiwrap@nginx.service

Edit the resulting files, replacing %i with nginx (the user that will own the unix socket and that the service will run as). 

Some additional edits are needed to fcgiwrap@nginx.service so that when you enable the service, it automatically installs the needed socket:

    [Unit]
    Description=Simple CGI Server
    After=nss-user-lookup.target
    After=fcgiwrap@nginx.socket
    Requires=fcgiwrap@nginx.socket

    [Service]
    EnvironmentFile=/etc/sysconfig/fcgiwrap
    ExecStart=/usr/sbin/fcgiwrap ${DAEMON_OPTS} -c ${DAEMON_PROCS}
    User=nginx

    [Install]
    Also=fcgiwrap@nginx.socket
    WantedBy = multi-user.target


Enable the fcgiwrap service:

    # systemctl enable fcgiwrap@nginx

# Grant permissions

The Apache server runs as user apache. The NGINX server runs as user nginx. You'll need to add nginx to the apache and backuppc groups so that it can access the static files to be shared:

    # usermod -a -G apache nginx
    # usermod -a -G backuppc nginx

# Configure NGINX

Add /etc/nginx/conf.d/backuppc.conf with the following contents. Change backuppc.example.com to match your host name. Port 8080 is used here to allow you to continue using Apache until you're satisfied that NGINX is working properly. Once you're ready, disable Apache and change the port number to 80. (See the NGINX documentation for how to set up the server to listen on port 443 with SSL. It's pretty straightforward.)

    # BackupPC server
    
    server {
        # temporary while apache is still running, for testing
        listen 8080;
        server_name backuppc.example.com;
    
        root /usr/share/BackupPC/html;
    
        #location /BackupPC {
        location = / {
            fastcgi_pass unix:/run/fcgiwrap/fcgiwrap-nginx.sock;
            include /etc/nginx/fastcgi_params;
            fastcgi_param SCRIPT_FILENAME /usr/libexec/BackupPC/BackupPC_Admin;
            # we need the user so BPC can restrict access to different backups
            fastcgi_param REMOTE_USER $remote_user;
        }
        
        location /BackupPC/images {
            # images are in the root directory
            alias /usr/share/BackupPC/html;
        }
    
        location /favicon.ico {
            alias /usr/share/BackupPC/html/favicon.ico;
        }
    
        auth_basic "BackupPC";
        auth_basic_user_file /etc/BackupPC/apache.users;
    
    }
    
    # redirect short name to full name
    
    server {
        listen 8080;
        server_name backuppc;
        return 301 $scheme://backuppc.example.com:8080$request_uri;
    }

Start NGINX with:

    systemctl start nginx

Enable NGINX to start at boot:

    systemctl enable nginx
