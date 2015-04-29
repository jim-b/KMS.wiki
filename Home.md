---
Mikey-Sakke KMS
---
***

#1. Project overview
This work was part of a personal project to try and understand how the cryptography, often referred to as Mikey Sakke,  described in RFCs [6507](https://tools.ietf.org/html/rfc6507), [6508](https://tools.ietf.org/html/rfc6508) and (parts of) [6509](https://tools.ietf.org/html/rfc6509) worked. I had a few personal goals for this development:

* Produce a simple (as possible), easy to build, 'C' implementation using OpenSSL for the maths.

* To make it as clear as possible, by reference out to the RFCs (6507-6509), where specific calculations were described and expected results were indicated, so that these could be checked i.e. A learning exercise/ tool, useful to others trying to understand what is going on internally.

As part of my ECCSI-SAKKE [Mikey-Sakke](https://github.com/jim-b/Mikey-Sakke) investigations I also needed to be able to create my own key material, rather than rely on the RFC values alone. That work is this project with a (incredibly simple) text driven menu on top.
