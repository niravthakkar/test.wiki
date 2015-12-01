# Building Doxygen

Doxygen version 1.8.10 has been successfully built and tested for Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6 and SLES 11/12.

### Version
1.8.10


#### _**General Note:**_
_When following the steps below please use a standard permission user unless otherwise specified._

 
### Section 1: Install the following Dependencies

*	git (or git-core)
*	flex
*	bison
*	gcc
*	latex
*	gcc-c++
*	texlive-bibtex-bin
*	make
*	perl-Test-Simple.noarch
*	openssl
*	ghostcript
*	tar
*	unzip
*	cpan

#####  Additional dependencies required for RHEL6.6 and RHEL7.1

 *  qt-devel-4.8.5-8.el7.s390x
 *	texlive-epstopdf.noarch 
 *	texlive.s390x 

#####  Additional dependencies required for SLES11 and SLES12

 *  python-xml
 *	libxml2-tools 
 *	libqt4-devel 
 *	texlive

RHEL7.1:
```
	yum install -y git \
		flex \
		bison \
		gcc \
		gcc-c++ \
		texlive-bibtex-bin \
		make \
		perl-Test-Simple.noarch \
		openssl \
		wget \
		tar \
		cpan \
		qt-devel-4.8.5-8.el7.s390x \
        latex \
        ghostscript \
        texlive \
        unzip \
        texlive-epstopdf.noarch \
        texlive.s390x 
		
```
RHEL6.6:
```
	yum install -y git \
		flex \
		bison \
		gcc \
		gcc-c++ \
		texlive-bibtex-bin \
		make \
		perl-Test-Simple.noarch \
		openssl \
		wget \
		tar \
		cpan \
		qt-devel-4.8.5-8.el7.s390x \
        texlive-latex.s390x  \
        ghostscript \
        texlive \
        unzip \
        texlive-epstopdf.noarch \
        texlive.s390x 
		
```
SLES12:
```
	zypper install -y git \
		flex \
		bison \
		gcc \
		gcc-c++ \
		python-xml \
        libxml2-tools \
		libxml2-devel \
		texlive-bibtex-bin \
		make \
		perl-Test-Simple.noarch  \
		openssl \
		wget \
		tar \
		libqt4-devel \
		latex \
        ghostscript \
        texlive \
        unzip \
        graphviz \
        perl \
        perl-YAML \
        zip \
        texlive*

```
SLES11:
```
	zypper install -y git \
        flex \
        bison \
        gcc \
        gcc-c++ \
        make \
        openssl \
        wget \
        tar \
        libqt4-devel \
        libxml2-devel \
        texlive \
        ghostscript-devel \
        texlive-bin-tools \
        unzip \
        graphviz \
        python-xml \
        libxml2-devel\
        perl \
        perl-YAML \
        zip \
        texlive*

```

### Section 2: Install dependencies for make docs command

*	Install the required  Perl modules using CPAN and set the environment variables
	
		export PATH=$PATH:/root/perl5/bin
		export PERL5LIB=$PERL5LIB:/root/perl5/lib/perl5
		export PERL_LOCAL_LIB_ROOT=$PERL_LOCAL_LIB_ROOT:/root/perl5
		export PERL_MB_OPT=$PERL_MB_OPT:"--install_base \"/root/perl5\""
		export PERL_MM_OPT=$PERL_MM_OPT:"INSTALL_BASE=/root/perl5"
		cpan Test::More
		cpan File::Path

*	Install the required dependencies for Latex

		wget http://mirrors.ctan.org/macros/latex/contrib/multirow/multirow.sty
		wget  http://mirrors.ctan.org/macros/latex/contrib/import/import.sty 
		wget http://mirrors.ctan.org/macros/latex/contrib/xtab/xtab.dtx
		wget http://mirrors.ctan.org/macros/latex/contrib/xtab/xtab.ins 
		wget http://mirrors.ctan.org/macros/latex/contrib/xtab/xtab.pdf 
		latex xtab.ins 
		
		wget http://mirrors.ctan.org/macros/latex/contrib/sectsty/sectsty.dtx
		wget http://mirrors.ctan.org/macros/latex/contrib/sectsty/sectsty.ins 
		wget http://mirrors.ctan.org/macros/latex/contrib/sectsty/sectsty.pdf 
		latex sectsty.ins 
		
		wget http://mirrors.ctan.org/macros/latex/contrib/tocloft/tocloft.dtx 
		wget http://mirrors.ctan.org/macros/latex/contrib/tocloft/tocloft.ins 
		wget http://mirrors.ctan.org/macros/latex/contrib/tocloft/tocloft.pdf 
		latex tocloft.ins 
		
		wget http://mirrors.ctan.org/macros/latex/contrib/appendix/appendix.dtx 
		wget http://mirrors.ctan.org/macros/latex/contrib/appendix/appendix.ins 
		wget http://mirrors.ctan.org/macros/latex/contrib/appendix/appendix.pdf 
		latex appendix.ins 
		
		wget http://mirrors.ctan.org/macros/latex/contrib/tabu/tabu.dtx 
		wget http://mirrors.ctan.org/macros/latex/contrib/tabu/tabu.ins 
		wget http://mirrors.ctan.org/macros/latex/contrib/tabu/tabu.pdf 
		latex tabu.ins

* 	Perform the following steps for SLES12

		wget http://mirrors.ctan.org/support/epstopdf/epstopdf.pl 
		mv epstopdf.pl /usr/local/bin/epstopdf 
		chmod a+x /usr/local/bin/epstopdf
      
* 	The files are made available to Latex by placing at specific location 

		cp *.sty /usr/share/texmf/tex/latex/
		mktexlsr

### Section 3: Build and install Doxygen
1. Get the source

        git clone --branch Release_1_8_10 https://github.com/doxygen/doxygen.git/
        
2. Create a build directory where the output should be stored

        cd doxygen
        mkdir build
        cd build

3. Build CMAKE_2.8.12.1

        wget http://www.cmake.org/files/v2.8/cmake-2.8.12.1.tar.gz
        gzip -d cmake-2.8.12.1.tar.gz
        tar xvf cmake-2.8.12.1.tar
        cd cmake-2.8.12.1
        ./configure --prefix=/cmake-2.8.12.1/cmake
        make
        make install 

4. Build Doxygen using CMAKE

         cd ..
         cmake-2.8.12.1/bin/cmake -G "Unix Makefiles" -Dbuild_doc=ON -Dbuild_wizard=YES .. 
         make
         make docs
         make install 

5. Run the functional test suite

         make tests

### References:
https://github.com/doxygen/doxygen		

