# GNUmakefile

# Copyright (C) 2010, 2011, 2013, 2017, 2021 Thien-Thi Nguyen
#
# This program is free software; you can redistribute it and/or
# modify it under the terms of the GNU General Public License as
# published by the Free Software Foundation; either version 3, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
# General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <https://www.gnu.org/licenses/>.

GUILE := guile

ifeq "guile" "$(GUILE)"
setguile :=
else
setguile := GUILE='$(GUILE)' #
endif

top = guile-baux

info = $(addsuffix .info, $(top))
pdf = $(addsuffix .pdf, $(top))
html = $(addsuffix .html, $(top))

all: version.texi info

info: $(info)
pdf: $(pdf)
html: $(html)

other := $(wildcard o/*.list)
sup-texi = $(addsuffix .texi, version ref support-deps) \
           $(patsubst %.texg, %.texi, $(wildcard o/*.texg)) \
           $(patsubst %.list, %.texi, $(other))

$(info) : %.info : %.texi $(sup-texi)
	makeinfo -o $@ $<

pdf-grunge = aux cp cps fn ky log pg toc tp vr

$(pdf) : %.pdf : %.texi $(sup-texi)
	texi2pdf $<
	rm -f $(addprefix $*., $(pdf-grunge))

$(html) : %.html : %.texi $(sup-texi)
	makeinfo -o $@ --html --no-split $<

get-origin = git remote -v | sed '/^origin\t/!d;s///;s|/\.$$|/|'
canonical-origin := https://www.gnuvola.org/software/guile-baux.git

version.texi: ../ChangeLog
	$(setguile)../guile-baux-tool --version > TMP \
	|| { rm -f TMP ; exit 1 ; }
	sed 's/.* /@set VERSION /;1q' TMP > $@ && rm -f TMP
	date -r $< +'@set UPDATED %F %T UTC' >> $@
	echo '@set CANONORIGIN $(canonical-origin)' >> $@
	origin="$$($(get-origin))" ;					\
	test x"$$origin" = x && origin='$(canonical-origin)' ;		\
	echo "@set ORIGIN $$origin" >> $@ ;				\
	{ printf '@set OBLURB ' ;					\
	  if [ "$$origin" = '$(canonical-origin)' ] ;			\
	    then echo '(canonical).' ;					\
	    else echo '@*(Canonical: @url{$(canonical-origin)}.)' ;	\
	  fi ; } >> $@

gbaux-do	:= $(setguile)$(realpath ../guile-baux/gbaux-do)
tsar		:= $(gbaux-do) tsar $(strip $(tsar-opts) -c utf-8)
tsin		:= $(gbaux-do) tsin $(strip $(tsin-opts) -c utf-8)
mko		:= $(setguile)./mko

snippets	:= snippets

%.texi : %.texh $(snippets)
	$(tsin) -f $(snippets) $<

$(snippets): $(shell find ../guile-baux -type f \( -name '*.scm' -o -perm /+x \))
	$(tsar) update -f $@ $?

# The ‘(and)’ below is to avoid writing ‘#t’, for Emacs' sake.
define format-support-deps
(use-modules (ice-9 format) (srfi srfi-1) (srfi srfi-11))	\
(let-values (((y n) (partition (lambda (x)			\
                                 (pair? (cdr x)))		\
                               support-deps)))			\
  (format (and) "~A~%~:{~A: ~{~A~^, ~}~%~}~A~%~%"		\
          "@example"						\
          (map cons						\
               (map car y)					\
               (map list (map cdr y)))				\
          "@end example")					\
  (format (and) "~A~%(~A: ~{@t{~S}~^, ~}.)~%"			\
          "@noindent"						\
          "Standalone, i.e., no dependencies whatsoever"	\
          (map car n)))
endef

support-deps.texi: ../guile-baux-tool
	sed '/define support-deps/!d' $< > TMP
	$(GUILE) -l TMP -c '$(format-support-deps)' > $@ \
	|| { rm -f $@ ; exit 1 ; }
	rm -f TMP

o/%.texi : o/%.list
	$(mko) -o $@ $<

o/%.texi : o/%.texg ../other/%
	$(mko) -o $@ $<

clean:
	rm -f $(snippets) $(addprefix $(top)., $(pdf-grunge) html info)

# GNUmakefile ends here
