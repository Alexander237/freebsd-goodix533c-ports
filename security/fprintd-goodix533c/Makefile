
PORTNAME=	fprintd
DISTVERSIONPREFIX=	v
DISTVERSION=	1.94.5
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
COMMENT=	Fingerprint daemon with Goodix 533c support
WWW=		https://github.com/seaweeduk/goodix53x5-libfprint

LICENSE=	GPLv2
LICENSE_FILE=	${WRKSRC}/COPYING

BUILD_DEPENDS=	libfprint-goodix533c>=1.94.10_1:security/libfprint-goodix533c
RUN_DEPENDS=	libfprint-goodix533c>=1.94.10_1:security/libfprint-goodix533c

LIB_DEPENDS=	libbasu.so:devel/basu \
		libfprint-2.so:security/libfprint-goodix533c \
		libpolkit-gobject-1.so:sysutils/polkit

USES=		tar:bzip2 gettext gnome meson pkgconfig
USE_GNOME=	glib20 intltool

MESON_ARGS=	-Dlibsystemd=basu \
		-Dsystemd=false

INSTALL_TARGET=	install-strip

CONFLICTS_INSTALL=	fprintd

post-extract:
	${TAR} -xzf "${DISTDIR}/goodix53x5-tested-pr334-snapshot.tar.gz" -C "${WRKDIR}"

post-patch:
	cd ${WRKSRC} && ${PATCH} -p1 < ${GOODIX_WRKSRC}/patches/fprintd/1.94.5-milan-update-save.patch
	cd ${WRKSRC} && ${PATCH} -p1 < ${GOODIX_WRKSRC}/patches/fprintd/1.94.5-serviced-session.patch

.include <bsd.port.mk>

