Welcome to the python wiki!

import os
import sys
import crypt
import pwd
import getpass
username = raw_input("enetr username:")
shell = raw_input("enter shell path:")
password = getpass.getpass("Password:")
#command = raw_input('Created by nakkal1"
try:
    pwd.getpwnam('username')
    print ('username exist')
except KeyError:
    print('given user created.')
encPass = crypt.crypt(password,"22")
os.system("useradd -p "+encPass+ " -s "+ shell + " -m " + "-d "+ "/home/" + username+ " -c \""+ username+"\" " + username)
os.system("usermod -aG wheel "+ username)