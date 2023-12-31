# NAME

ezmlm-unsub - manually remove addresses from a mailing list

# SYNOPSIS

**ezmlm-unsub** *dir* \[ *box**@***domain* ...* \]

# DESCRIPTION

**ezmlm-unsub** removes each address *box**@***domain** from the mailing
list stored in *dir*.

If *box**@***domain** is not on the mailing list, **ezmlm-unsub** keeps
it off.

**ezmlm-unsub** converts *domain* to lowercase before removing
*box**@***domain** from the mailing list.

# SEE ALSO
[ezmlm-list(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-list.1),
[ezmlm-manage(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-manage.1),
[ezmlm-make(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-make.1),
[ezmlm-send(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-send.1),
[ezmlm-sub(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-sub.1),
[ezmlm(5)](https://github.com/indimail/ezmlm/wiki/ezmlm.5),
