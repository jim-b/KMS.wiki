---
Mikey-Sakke KMS
---
***

#1. Project overview
This work was part of a personal project to try and understand how the cryptography, often referred to as Mikey Sakke,  described in RFCs [6507](https://tools.ietf.org/html/rfc6507), [6508](https://tools.ietf.org/html/rfc6508) and (parts of) [6509](https://tools.ietf.org/html/rfc6509) worked. I had a few personal goals for this development:

* Produce a simple (as possible), easy to build, 'C' implementation using OpenSSL for the maths.

* To make it as clear as possible, by reference out to the RFCs (6507-6509), where specific calculations were described and expected results were indicated, so that these could be checked i.e. A learning exercise/ tool, useful to others trying to understand what is going on internally.

As part of my ECCSI-SAKKE [Mikey-Sakke](https://github.com/jim-b/Mikey-Sakke) investigations I also needed to be able to create my own key material, rather than rely on the RFC values alone. That work is this project with a (incredibly simple) text driven menu on top.

## 1.1. Restrictions on use
None that I know of; You can use this code for free following the Apache 2.0 License, including the _kudos clause_ provided by the NOTICE text file.

I'm not of entirely up to speed on licensing issues, if something's wrong or I've stepped on anyone else's toes, let me know and I'll put it right.

## 1.2. Mikey-Sakke Overview
As this project __requires__ the ECCSI-SAKKE project to work and this has a wiki covering Mikey-Sakke and how that project is constructed and works, I would suggest a quick read of that [here](https://github.com/jim-b/ECCSI-SAKKE/wiki).


***
# 2. KMS Menu Structure

The KMS provides a simple text based menu system as shown below:

![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_MenuStructure.png)

The code has the ability to store multiple KMS, Community and Users. Note! This implementation allows each KMS to have multiple Communities and these communities to have (obviously) multiple Users as shown here:
 
![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_KMSCommunityUser.png)

***
# 3. Building the project

Building on Linux. Development machine was CentOS 6.

This project makes use of the [ECCSI-SAKKE](https://github.com/jim-b/ECCSI-SAKKE) crypto library files that can be cloned by:

    git clone https://github.com/jim-b/ECCSI-SAKKE.git

and then made following the instructions [here](https://github.com/jim-b/ECCSI-SAKKE/wiki#4-building-the-project).

Once that (ECCSI-SAKKE) project has been made we revert to making this (KMS) project.

We need to tell the make script where it can find the ECCSI-SAKKE crypto library files. To do this you modify the 
__ECCSI_SAKKE_DIR__ attribute in the _make-kms_ file, for example:

    ECCSI_SAKKE_DIR=/home/_myname_/ECCSI-SAKKE

Next, we need to make the _make-kms_ script executable, so you need to:

    chmod 775 make-kms

Then to make, run the simple make script:

    ./make-kms

Finally, in order to run the KMS program you will need to make the libraries location accessible. The easiest way to do this on linux systems is to add the libraries location to LD_LIBRARY_PATH as follows (using the same data as above):

    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/_myname_/ECCSI-SAKKE/lib

To run the program:

    ./kms

## 3.1. Display options
The ECCSI-SAKKE crypto library by default displays lots of DEBUG information, that links out to the relevant RFCs. I __strongly__ suggest you turn this debug off, unless you want to see the detailed calculation described. To turn of the debug you should comment out the following line:

    #define ES_OUTPUT_DEBUG

from:

    src/utils/log.h

in __the ECCSI-SAKKE project__ and rebuild it. Then rebuild this (KMS) project.

As is indicated in the previous [Directory/ File Layout]() section, _community_, _user_ and _kms_ information is stored in a directory named _storage_. If you want to have these files stored in another directory at some point in the future, you should modify:

    STORAGE_ROOT 

in 

    inc/globals.h

in __the ECCSI-SAKKE project__ and rebuild it. Then rebuild this (KMS) project again.

***
# 4. Architecture

This project uses the ECCSI-SAKKE project, not only for some required cryptographic functions, but also:
  * _Community_ and _User_ data storage.
  * Pseudo Random Number Generation.
  * Log handling.

# 4.1. Software structure
The software structure follows a similar (though simpler) model to that implemented for the ECSSI/ SAKKE project and is shown below.

![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_CodeStructure1.png)

# 4.2. Directory/ File Layout 
The following diagram shows the directory/ file layout structure with links out to the ECCSI-SAKKE libraries.

![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_DirectoryHierachy.png)

***
# 5. Using the KMS

# 5.1. Creating a KMS

    Main Menu
    =========
        0 Exit
        1 KMS Management
        2 Community Management
        3 User Management
    Selection: 1

    KMS Menu
    --------
        0 - Return to previous menu
        1 - List KMS
        2 - Add KMS
        3 - Delete KMS
        4 - List KMS Details
    Selection: 2
        Enter name of new KMS: kms.mikey-sakke.org
        Enter a version for these KMS data (optional): 1.0
        Enter an owner for these KMS data (optional): Jim Buller
        Do you want to use RFC values, rather than random? (y/n): n
    KMS save successful

    KMS Menu
    --------
        0 - Return to previous menu
        1 - List KMS
        2 - Add KMS
        3 - Delete KMS
        4 - List KMS Details
    Selection: 0

# 5.2. Creating a Community

    Community Menu
    --------------
        0 - Return to previous menu
        1 - List Communities
        2 - Add Community
        3 - Delete Community
        4 - List Community Details
    Selection: 2
        Name of new community     : community.mikey-sakke.org
        Version (optional)        : 1.0
        Select KmsUri             :
            1 - kms.mikey-sakke.org
            2 - aliceandbob.co.uk
        Selection: 1
        Issuer (optional)         :
        Valid From (optional)     :
        Valid To (optional)       :
        Revoked (y|n default 'N') :
        User ID Format (optional) :
        KMS domain list (optional):
    Community save successful

    Community Menu
    --------------
        0 - Return to previous menu
        1 - List Communities
        2 - Add Community
        3 - Delete Community
        4 - List Community Details
    Selection: 0

# 5.3. Creating a User
    Main Menu
    =========
        0 Exit
        1 KMS Management
        2 Community Management
        3 User Management
    Selection: 3

    UserMenu
    --------
        0 - Return to previous menu
        1 - List Users
        2 - Add User
        3 - Delete User
        4 - List User Details (to send)
    Selection: 2
        Note! entries are not validated.
        Enter date validity for new User (YYYY-MM): 2015-04
        Enter identify of new User (e.g. tel:+number): tel:+441111111111
        Which community is the new user part of:
            1 - community.mikey-sakke.org
            2 - aliceandbob.co.uk
        Selection: 1
        Do you want to use RFC values, rather than random? (y/n): n
    User save successful

    Community Menu
    --------------
        0 - Return to previous menu
        1 - List Communities
        2 - Add Community
        3 - Delete Community
        4 - List Community Details
    Selection: 0

# 5.4. Using generated data

***
# 6. Doxygen
There is some limited doxygen documentation in the project. To access this you need to install doxygen.

On Linux, you need to install the following repositories (using yum, apt, whatever), or their equivalents. The following assumes CentOS 6:

 * yum install graphviz
 * yum install boost-graph
 * yum install texlive
 * yum install texlive-utils
 * yum install doxygen

Then (from inside the top level directory, where you cloned this project):

    doxygen Doxyfile

Next, open your web browser (on the same machine) and open file:
 
    file://<path-to-this-dir>/doxygen_output/html/index.html

***
# 7. APIs





