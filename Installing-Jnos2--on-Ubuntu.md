Installation of jnos2 on Ubuntu
---------------------

The ncurses development package is not installed, use :

   RHEL systems : yum install ncurses-devel

 UBUNTU systems : sudo apt-get install libncurses5-dev libncursesw5-dev

The openssl development package is not installed, use :

   RHEL systems : yum install openssl-devel

 UBUNTU systems : sudo apt-get install libssl-dev

        INP2011 is defined in config.h - recommending '#undef INP2011' !!!

        forcing compiler option '-fsigned-char'
         (critical for PI devices and ARM based systems)


* Make jnos2 folder in home directory<br><br>
  `mkdir ~/json2`<br>
  `cd ~/jnos2`

* Get repository from github<br><br>
  `git clone https://github.com/mlangelaar/jnos2`

