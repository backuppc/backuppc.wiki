The Apache web server is a superior platform under heavy when provided with adequate memory. NGINX operates with far less memory and is superior at serving static content. (NGINX has no ability to execute dynamic content and depends on separate application servers to execute Common Gateway Interface applications (CGI).) Because of the high memory demands of the BackupPC server when used with the rsyncd protocol, running it on NGINX can provide better memory usage.

NGINX is not available as a package in the CentOS repository. Several 3rd parties, including the NGINX team, provided packaged solutions. The repository provided by NGINX will give you the latest features. You can choose either their stable build or the more experimental mainline build by selecting one of two repos. [Detailed instructions for installing NGINX from a repository.](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/#prebuilt_redhat)

To run the BackupPC CGI script (an ELF binary), you'll need a suitable application server. fcgiwrap works well for this and is available from the EPEL repo. [Instructions for installing the EPEL repository.](https://fedoraproject.org/wiki/EPEL) Install the fcgiwrap package with yum:

`yum install fcgiwrap`

