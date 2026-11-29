PORTNAME=	libfprint
DISTVERSIONPREFIX=	v
DISTVERSION=	1.94.10
PORTREVISION=	1
PKGNAMESUFFIX=	-goodix533c
CATEGORIES=	security
MASTER_SITES=	https://gitlab.freedesktop.org/libfprint/${PORTNAME}/-/archive/v${DISTVERSION}/:upstream \
		file://${.CURDIR}/files/:overlay
DISTFILES=	${PORTNAME}-v${DISTVERSION}.tar.bz2:upstream \
		goodix53x5-tested-pr334-snapshot.tar.gz:overlay
EXTRACT_ONLY=	${PORTNAME}-v${DISTVERSION}.tar.bz2
WRKSRC=		${WRKDIR}/${PORTNAME}-v${DISTVERSION}
GOODIX_WRKSRC=	${WRKDIR}/goodix53x5-overlay

MAINTAINER=	alex@localhost
COMMENT=	Fingerprint library with experimental Goodix 533c support
WWW=		https://github.com/seaweeduk/goodix53x5-libfprint

LICENSE=	LGPL21
LICENSE_FILE=	${WRKSRC}/COPYING

LIB_DEPENDS=	libgusb.so:devel/libgusb \
		libpixman-1.so:x11/pixman \
		libdeflate.so:archivers/libdeflate

USES=		tar:bzip2 gnome meson pkgconfig python:env shebangfix ssl


USE_GNOME=	glib20
USE_LDCONFIG=	yes

SHEBANG_GLOB=	*.py

MESON_ARGS=	-Ddrivers=goodix53x5 \
		-Dudev_hwdb=disabled \
		-Dudev_rules=disabled \
		-Dgoodix53x5_debug=false

INSTALL_TARGET=	install-strip

CONFLICTS_INSTALL=	libfprint

OPTIONS_DEFINE=		DOCS GIR GTK_EXAMPLES TEST
OPTIONS_DEFAULT=	DOCS
OPTIONS_SUB=		yes

GIR_DESC=		Install glib introspection support
GTK_EXAMPLES_DESC=	Install GTK examples

DOCS_BUILD_DEPENDS=	gtkdoc-scan:textproc/gtk-doc
DOCS_MESON_TRUE=	doc

GIR_MESON_TRUE=		introspection

GTK_EXAMPLES_USE=	GNOME=gtk30
GTK_EXAMPLES_MESON_TRUE=	gtk-examples

TEST_MESON_TRUE=	installed-tests

post-extract:
	${TAR} -xzf "${DISTDIR}/goodix53x5-tested-pr334-snapshot.tar.gz" -C "${WRKDIR}"

post-patch:
	${CP} -R ${GOODIX_WRKSRC}/drivers/goodix53x5 ${WRKSRC}/libfprint/drivers/
	${CP} -R ${GOODIX_WRKSRC}/tests/. ${WRKSRC}/tests/
	cd ${WRKSRC} && ${PATCH} -p1 < ${GOODIX_WRKSRC}/patches/libfprint/libfprint-update-result.patch
	cd ${WRKSRC} && ${PATCH} -p1 < ${GOODIX_WRKSRC}/patches/libfprint/libfprint-goodix53x5-usb-persist.patch
	cd ${WRKSRC} && ${PATCH} -p1 < ${GOODIX_WRKSRC}/patches/libfprint/libfprint-idle-suspend-notify.patch
	cd ${WRKSRC} && ${PATCH} -p1 < ${GOODIX_WRKSRC}/meson-integration.patch

.include <bsd.port.mk>
