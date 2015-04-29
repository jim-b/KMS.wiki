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

## 1.2. Other implementations
There was an existing PoC (Proof of Concept) implementations which was invaluable to me in developing this project, for cross checking expected values. I have **a great deal** of respect for the people who worked on this it was fine work. If you get the chance to check out that version, you can find it here [Secollab's Mikey-Sakke implementation](https://bitbucket.org/secollab/libmikey-sakke/wiki/Home).

I have recently heard of another implementation [Secure Chorus](https://bitbucket.org/securechorus). I do not know for sure if this is the product of the Secure Chorus Group _per se_. Also, I have not checked it out to have a look as I've been to busy doing this.

If you're investigating Mikey Sakke you might want to have a look at either or both of these two as well (or others, if you can find them) and decide, with respect to what you are trying to achieve, what works for you. The other two look to me like they are trying to provide a more complete solution, whereas this project solely concerns itself with the core ECCSI/ SAKKE crypto i.e. no peer interaction with Mikey, or, KMS interaction using the Secure Chorus specifications. Pick what's right for you.

If you know of any other freely implementations please let me know and I'll add them here (see Contact Details below).

##1.3. High Level Menu Structure
The diagram below shows how the simple KMS menu structure provided with this project allows you to manage KMS, Ciommunities and Users.

![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_MenuStructure.png)

The code has the ability to store multiple KMS, Community and Users. Note! This implementation allows each KMS to have multiple Communities and these communities to have (obviously) multiple Users as shown here:
 
![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_KMSCommunityUser.png)
 
# 2. Mikey Sakke Overview
***
As well as the RFCs detailed above, there are some wiki Pages:

  * [ID based cryptography](http://en.wikipedia.org/wiki/ID-based_cryptography)
  * [ID based encryption](http://en.wikipedia.org/wiki/ID-based_encryption)
  * [Sakke](http://en.wikipedia.org/wiki/Sakai%E2%80%93Kasahara_scheme)

Is that all too confusing? Has your brain seeped out through your ears in a desperate attempt to escape from the maths? Fear not, most of it is probably only understandable to a few people, and I'm not one of them either... instead I give you a brief [Bluffers Guide To IBE](https://github.com/jim-b/ECCSI-SAKKE/wiki/A-Bluffers-Guide-To-IBE) explaining why this is actually _interesting_, and with no maths.

***
# 3. Architecture
***

***
# 4. Building the project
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

## 4.1. Display options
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

![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_CodeStructure1.png)

![](https://raw.githubusercontent.com/wiki/jim-b/KMS/images/KMS_DirectoryHierachy.png)




