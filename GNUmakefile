# GNUmakefile for Guile-BAUX

# Copyright (C) 2010 Thien-Thi Nguyen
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
# along with this software; see the file COPYING.  If not, write to
# the Free Software Foundation, Inc., 51 Franklin Street, Fifth Floor,
# Boston, MA 02110-1301, USA.

all: guile-baux-tool docs

check install installcheck:
	@echo 'Nothing to do for "make $@"'.

docs:
	$(MAKE) -C doc info

gbaux-do	:= $(realpath guile-baux/gbaux-do)
program 	:= -perm /+x
support 	:= -name '*.scm'
tmp-dep-files	:= $(addsuffix -deps, program support)

%-deps:
	find guile-baux -type f $($*) -print0 \
	  | $(gbaux-do) inner-upstream -z --common '(guile-baux)' \
	      --leaf --format "(define $*-deps '~S)~%" > $@

guile-baux-tool: guile-baux-tool.in ChangeLog
	$(MAKE) $(tmp-dep-files)
	git log --pretty=format:'%ci %h' \
	  | sed 's/:.. [+-].... /./;s/[-:]//g;y/ /./' \
	  | sed 's/.*/s|VERSION|&|/' \
	  > TMP
	sed -f TMP -e '2s|@dir@|'"$$(pwd)"'|' \
		   -e '/;;; program deps/r program-deps' \
		   -e '/;;; support deps/r support-deps' \
	  $< > $@
	chmod +x $@
	rm TMP $(tmp-dep-files)

symlink: guile-baux-tool
	@test "$(to)" || { echo 'usage: $(MAKE) symlink to=FILENAME' ; false ; }
	ln -s $(abspath $<) $(to)

update:
	git pull
	$(MAKE)

extradist := $(addprefix doc/, guile-baux.info version.texi ref.texi snippets)

dist: guile-baux-tool docs
	dd=guile-baux-$$(./$< --version | sed 's/.* //;1q') ;	\
	rm -rf $$dd ; mkdir $$dd ;				\
	cp -p --parents $(extradist) $$(git ls-files) $$dd ;	\
	GZIP=--best tar czf $$dd.tar.gz $$dd ;			\
	rm -rf $$dd ; tar tzf $$dd.tar.gz

# GNUmakefile ends here
