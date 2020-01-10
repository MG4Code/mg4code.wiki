* **Password **(Check /etc/passwd)

* **Adding User**
  * Add user to sudoers
    * add user directly to sudoers
    * add user file to sudoers.d: it is better to have users here as the distribution update can overwrite the "sudoers" file.

* **File Permission (chmod)** 
https://www.pluralsight.com/blog/it-ops/linux-file-permissions

* **User Permission (usermod)** 
  * we can add user to sudoers or add user to group that has the specific permissions.

### man page
* man -wK "String for search"
* man -wk command
* apropos command

**Link**
* https://help.ubuntu.com/community/Sudoers
* https://developers.redhat.com/blog/2018/08/15/how-to-enable-sudo-on-rhel/
* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/2/html/Getting_Started_Guide/ch02s03.html