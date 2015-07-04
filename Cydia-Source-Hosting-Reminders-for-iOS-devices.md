The following reminds of the steps to take care of in order to completely control Cydia Source Hosting (using **Git**) from your iOS device: 

1. Install **Git** (**Source:** Cydia's default repo)

2. Install **Perl** (**Source:** http://coolstar.org/publicrepo/)

3. Copy ``dpkg-scanpackages`` to ``/usr/bin`` and ``dpkg-gettext.pl`` to ``/usr/local/lib/5.14.4/arm-iphoneos-2level/``

4. Solve SSL certificate problem by using [ca-bundle.crt](https://raw.githubusercontent.com/bagder/ca-bundle/master/ca-bundle.crt) with the **Git** command:
``git config --global http.sslCAInfo /path/to/ca-bundle.crt``