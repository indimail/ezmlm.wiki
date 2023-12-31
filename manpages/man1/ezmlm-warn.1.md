# NAME

ezmlm-warn - send out bounce warnings

# SYNOPSIS

**ezmlm-warn** *dir*

# DESCRIPTION

**ezmlm-warn** sends out warning messages for the mailing list stored in
*dir*.

**ezmlm-warn** scans *dir**/bounce*** for bounce messages received by
**ezmlm-return**. If it sees a distribution bounce for
*box**@***domain** received more than ten days ago, it sends
*box**@***domain** a list of all the message numbers missed recently,
and deletes the bounce. If it sees a warning bounce for
*box**@***domain** received more than ten days ago, it sends
*box**@***domain** a probe, and deletes the bounce.

**ezmlm-warn** will not send a warning or probe to an address that is
not currently a subscriber.

# SEE ALSO
[ezmlm-make(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-make.1),
[ezmlm-return(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-return.1),
[ezmlm(5)](https://github.com/indimail/ezmlm/wiki/ezmlm.5),
