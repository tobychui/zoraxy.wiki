# Release Candidates (RC) Releases

Some of the Zoraxy releases contains the suffix rc-x, where x is a number usually between 1 to 5, which means they are release candidates which require community help testing. The release scheme usually goes like this

## RC-1
This is a new version of Zoraxy that integrated most of the new community contributed features and bug fixes. These features might be unstable and require further testing before using in production, so unless you love to tinker with the new features, it would generally recommend that you upgrade in rc2 or rc3 instead.

## RC-2
RC2 is the release where majority of my local work will get merged into the upcoming version of Zoraxy. After merging this version will get tested in my homelab. So you can expect the rc-2 to be usable but might encounter some stability issues. 

Sometime our ACME maintainer would also add his code here (or sometime in rc-3, depending on his availability). If you have encountered TLS / SSL renew related issues, you can check if there are any changes in the ACME modules or wait until RC-3.

## RC-3
Release for stability test, if nothing goes wrong this will be pretty much identical as RC-4 if not with some documentation or README file updates.

## RC-4 or higher
Fix of stability issues encountered during RC-3 tests, might occasionally include security patches and UI bug fixes. 
