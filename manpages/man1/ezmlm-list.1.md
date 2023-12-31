# NAME

ezmlm-list - show the addresses on a mailing list

# SYNOPSIS

**ezmlm-list** *dir*

# DESCRIPTION

**ezmlm-list** prints the subscriber list for the mailing list stored in
*dir*, one address per line.

**WARNING:** Unless you have disabled automatic subscriptions, the
addresses in a mailing list are under the control of a possibly
malicious remote user. **ezmlm-list** does not strip control characters.

# SEE ALSO
[ezmlm-sub(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-sub.1),
[ezmlm-unsub(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-unsub.1),
[ezmlm(5)](https://github.com/indimail/ezmlm/wiki/ezmlm.5),
