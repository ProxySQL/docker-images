FROM almalinux:9
LABEL authors="Miro Stauder <miro@sysown.com>"

# install from epel
RUN dnf install epel-release -y && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-9

# clang & build tools
RUN dnf install -y \
	make cmake automake bison flex \
	git patch which \
	bzip2 tar wget

# try avoiding pulling gcc as dependency
RUN dnf install -y --setopt=install_weak_deps=False --best \
	clang lld compiler-rt \
	rpm-build \
	python3 \
	libtool \
	pkg-config

#RUN clang --version
#RUN gcc --version

# proxysql build dependencies
RUN yum install -y \
	openssl openssl-devel \
	gnutls gnutls-devel \
	libunwind libunwind-devel \
	perl-IPC-Cmd \
	perl-FindBin \
	libuuid-devel \
	zlib-devel \
	libicu-devel \
	libevent-devel \
	systemd-rpm-macros

# cleanup rpm cache
RUN yum clean all && \
	rm -rf /var/cache/yum

# configure git safe dir
RUN git config --global --add safe.directory '*'

ENV CC=clang
ENV CXX=clang++

RUN ${CXX} --version

# build && install current cmake
#RUN cd /root && wget --no-check-certificate https://cmake.org/files/v3.22/cmake-3.22.1.tar.gz && tar -zxf cmake-3.22.1.tar.gz && cd cmake-3.22.1 && ./configure && gmake -j$(nproc) && gmake install && cd .. && rm -rf cmake-3.22.1.tar.gz cmake-3.22.1
# better version already provided

# remove gcc pulled in as clang dependency
RUN rpm -e --nodeps gcc gcc-c++

# Use the libctf libraries shipped by the installed GCC toolset, if present.
RUN set -eu; \
    toolset=$(rpm -qa --qf '%{NAME}\n' 'gcc-toolset-*-binutils' | sort -V | tail -n 1); \
    if [ -n "$toolset" ]; then \
        libdir=$(rpm -ql "$toolset" | sed -n 's|/libctf-nobfd.so.0.0.0$||p'); \
        test -f "$libdir/libctf.so.0.0.0"; \
        test -f "$libdir/libctf-nobfd.so.0.0.0"; \
        ln -fs "$libdir/libctf.so.0.0.0" /usr/lib64/libctf.so.0.0.0; \
        ln -fs "$libdir/libctf-nobfd.so.0.0.0" /usr/lib64/libctf-nobfd.so.0.0.0; \
    fi; \
    readelf --version; \
    objcopy --version
