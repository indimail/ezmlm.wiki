# NAME

ezmlm-make - create a new mailing list

# SYNOPSIS

**ezmlm-make** \[ **-aApP** \] *dir* *dot* *local* *host*

# DESCRIPTION

**ezmlm-make** sets up a new mailing list, *local**@***host**, along
with several extra addresses to handle administrative requests.

All mailing list information is stored in a new directory, *dir*. *dir*
must be an absolute pathname, starting with a slash.

**ezmlm-make** sets up four **.qmail** files: *dot*, *dot**-owner***,
*dot**-return-default***, and *dot**-default***. You should make sure
that messages to *local**@***host**, *local**-owner@***host**, etc. are
controlled by these **.qmail** files.

Typical use of **ezmlm-make** by a normal user:

       ezmlm-make ~/SOS ~/.qmail-sos joe-sos isp.net

Typical use of **ezmlm-make** by **alias**:

       ezmlm-make ~alias/SOS ~alias/.qmail-sos sos isp.net

# OPTIONS

**-a**  
(Default.) Archived. **ezmlm-make** will touch *dir**/archived***, so
that **ezmlm-send** will archive new messages.

**-A**  
Not archived.

**-p**  
(Default.) Public. **ezmlm-make** will touch *dir**/public***, so that
**ezmlm-manage** will respond to administrative requests.

**-P**  
Private.

# SEE ALSO
[ezmlm-manage(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-manage.1),
[ezmlm-send(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-send.1),
[ezmlm-sub(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-sub.1),
[ezmlm-unsub(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-unsub.1),
[ezmlm(5)](https://github.com/mbhangui/ezmlm/wiki/ezmlm.5),
