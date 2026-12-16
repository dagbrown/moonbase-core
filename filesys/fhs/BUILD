if [[ "${DESTDIR:-off}" == off ]] then
    prepare_install
fi &&

# / Requirements
mkdir -p ${DESTDIR}/{bin,boot,dev,etc,lib,media,mnt,opt,sbin,srv,tmp,usr,var} &&

# / Specific Options
mkdir -p ${DESTDIR}/{home,root} &&
chmod 0700 ${DESTDIR}/root &&

# /etc Requirements
mkdir -p ${DESTDIR}/etc/opt &&

# /etc Specific Options
ln -sf /proc/self/mounts ${DESTDIR}/etc/mtab &&

# /lib Specific Options
mkdir -p ${DESTDIR}/lib/modules &&

# /usr Requirements
mkdir -p ${DESTDIR}/usr/{bin,include,lib,local,sbin,share} &&

# /usr Specific Options
mkdir -p ${DESTDIR}/usr/{games,src} &&

# /usr/local Requirements
mkdir -p ${DESTDIR}/usr/local/{bin,etc,games,include,lib,man,sbin,share,src} &&

# /usr/share Requirements
mkdir -p ${DESTDIR}/usr/share/{man,misc} &&

# /usr/share Specific Options
mkdir -p ${DESTDIR}/usr/share/games &&

# /var Requirements
mkdir -p ${DESTDIR}/var/{cache,lib,local,log,opt,spool,tmp} &&
chmod 1777 ${DESTDIR}/tmp ${DESTDIR}/var/tmp &&
# /var Systemd addition
ln -sfT ../run ${DESTDIR}/var/run &&
ln -sfT ../run/lock ${DESTDIR}/var/lock &&

# /var Specific Options
mkdir -p ${DESTDIR}/var/games &&

# Linux addition
mkdir -p ${DESTDIR}/{proc,sys} &&

# / Systemd addition
mkdir -p ${DESTDIR}/run/lock &&

# ld.so.conf and ld.so.conf.d
mkdir -p ${DESTDIR}/etc/ld.so.conf.d &&

# Always overwrite ld.so.conf with our version
install -Dm644 $SCRIPT_DIRECTORY/templates/etc/ld.so.conf ${DESTDIR}/etc/ld.so.conf &&

# Migration code
if [ ! -e "/etc/nsswitch.conf" ] || [ "$(md5sum /etc/nsswitch.conf | cut -d' ' -f1)" == "3579b33b39600875ee113b4b63e895c5" ]; then
  install -Dm644 $SCRIPT_DIRECTORY/templates/etc/nsswitch.conf ${DESTDIR}/etc/nsswitch.conf
fi
