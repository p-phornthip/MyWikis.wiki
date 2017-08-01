---
generator: 'DocBook XSL Stylesheets V1.79.0'
---

<div class="book" lang="en">

<div class="titlepage">

<div>

<div>

</div>

<div>

User Manual {#user-manual .subtitle}
-----------

</div>

<div>

<div class="authorgroup">

<div class="author">

### [Together Teamsolutions Co., Ltd.]{.firstname} {#together-teamsolutions-co.-ltd. .author}

</div>

</div>

</div>

<div>

Copyright © 2017 Together Teamsolutions Co., Ltd.

</div>

<div>

<div class="legalnotice">

[]{#N40039}
Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with the
invariant sections being "Introduction", "Installation Guide", "User
Guide","Build Guide", "Release Notes", "Appendix A. GNU Free
Documentation License", the front-cover and back-cover texts. A copy of
the license is included in the section entitled "GNU Free Documentation
License".

Together Teamsolutions Co., Ltd. DISCLAIMS ALL WARRANTIES, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTY THAT THE USE OF THE
INFORMATION HEREIN WILL NOT INFRINGE ANY RIGHTS OR ANY IMPLIED
WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE.

While every precaution has been taken in the preparation of this
document, the publisher assumes no responsibility for errors or
omissions, or for damages resulting from the use of the information
contained in this document.

The Together logos are registered trademarks of GrECo International
Holding AG.

</div>

</div>

</div>

------------------------------------------------------------------------

</div>

<div class="toc">

**Contents**

[[1. Introduction](#N4004B)]{.chapter}
[[2. Installation Guide](#N40054)]{.chapter}
[[Prerequisites](#N40059)]{.sect1}
[[Installation](#N4007D)]{.sect1}
[[How to do a silent installation](#N4013D)]{.sect1}
[[3. User Guide](#N40154)]{.chapter}
[[How to use CDS in your projects follows the standard PDF document
layout](#N40159)]{.sect1}
[[4. Build Guide](#N401C4)]{.chapter}
[[Prerequisites](#N401C9)]{.sect1}
[[Preparing the build environment](#N401DB)]{.sect1}
[[Compiling and building](#N401F4)]{.sect1}
[[Packaging distributions](#N40203)]{.sect1}
[[5. Release Notes](#N4021F)]{.chapter}
[[Release 1.5-1](#N40224)]{.section}
[[Release 1.4-1](#N40233)]{.section}
[[Release 1.3-1](#N4024B)]{.section}
[[Release 1.2-1](#N4025A)]{.section}
[[Release 1.1-1](#N40275)]{.section}
[[Release 1.0-1](#N40284)]{.section}
[[A. GNU Free Documentation License](#N40294)]{.appendix}

</div>

<div class="list-of-figures">

**List of Figures**

2.1. [Welcome setup wizard](#N40091)
2.2. [License agreement](#N400AD)
2.3. [Choose Install location](#N400C9)
2.4. [Choose Start Options](#N400E5)
2.5. [Installation Complete](#N40101)
2.6. [Setup Completed](#N4011D)

</div>

<div class="chapter">

<div class="titlepage">

<div>

<div>

</div>

</div>

</div>

Common DocBook Style (CDS) is a customize XSL (EXtensible Stylesheet
Language) to transform XML documents into other formats, like HTML, FO
and PDF. CDS requires Docbook-XSL for the Docbook standard functions.
The custom XSL reproduce a title page, fonts, body pages with header and
footer, some words and font colors follow Together/GrECo DocBook styles.

</div>

<div class="chapter">

<div class="titlepage">

<div>

<div>

</div>

</div>

</div>

<div class="toc">

**Contents**

[[Prerequisites](#N40059)]{.sect1}
[[Installation](#N4007D)]{.sect1}
[[How to do a silent installation](#N4013D)]{.sect1}

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N40059}Prerequisites {#prerequisites .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   [Java Development Kit
    (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html){.ulink}
    version 8 for Windows x64

-   Xalan version 2.7.2

-   Docbook-XSL version 1.78.1

-   Docbook-DTD version 5.0

</div>

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N4007D}Installation {#installation .title style="clear: both"}
-----------------------

</div>

</div>

</div>

<div class="orderedlist">

1.  Double click on the setup file for start the installation.

2.  First screen show the setup Wizard screen and click "Next" button.

    <div class="figure">

    []{#N40091}
    **Figure 2.1. Welcome setup wizard**

    <div class="figure-contents">

    <div class="mediaobject" align="center">

    ![Welcome setup wizard](images/manual/setup_welcome.png)

    </div>

    </div>

    </div>

    \

3.  License Agreement. Please read the license terms before and checked
    to accept this license then click 'Next' button to the next page.

    <div class="figure">

    []{#N400AD}
    **Figure 2.2. License agreement**

    <div class="figure-contents">

    <div class="mediaobject" align="center">

    ![License agreement](images/manual/setup_license.png)

    </div>

    </div>

    </div>

    \

4.  Choose Install Location. Choose the destination folder path for
    install the application and click 'Next' button to next step.

    <div class="figure">

    []{#N400C9}
    **Figure 2.3. Choose Install location**

    <div class="figure-contents">

    <div class="mediaobject" align="center">

    ![Choose Install location](images/manual/setup_dir.png)

    </div>

    </div>

    </div>

    \

5.  Choose Start options. Choose from the following options to configure
    your application start options. Click 'Install' button.

    <div class="figure">

    []{#N400E5}
    **Figure 2.4. Choose Start Options**

    <div class="figure-contents">

    <div class="mediaobject" align="center">

    ![Choose Start Options](images/manual/setup_startMenu.png)

    </div>

    </div>

    </div>

    \

6.  Installation Complete, CDS installation is completed successfully.
    Click 'Next' button to last page.

    <div class="figure">

    []{#N40101}
    **Figure 2.5. Installation Complete**

    <div class="figure-contents">

    <div class="mediaobject" align="center">

    ![Installation Complete](images/manual/setup_progress.png)

    </div>

    </div>

    </div>

    \

7.  Completing the Setup Wizard. You can check on show document to read
    the manual of CDS. Click on the 'Finish' button to successful
    installation.

    <div class="figure">

    []{#N4011D}
    **Figure 2.6. Setup Completed**

    <div class="figure-contents">

    <div class="mediaobject" align="center">

    ![Setup Completed](images/manual/setup_finish.png)

    </div>

    </div>

    </div>

    \

    <div class="note" style="margin-left: 0.5in; margin-right: 0.5in;">

    ### Note {#note .title}

    If you use Adobe Reader version 10.0 or later when you check on
    "Show Documentation". The document cannot open by the installer if
    Adobe Reader has enabled "Protected Mode". If you want to open the
    document after the installation. Please disable "Protected Mode".
    For more details, please see
    <https://www.adobe.com/devnet-docs/acrobatetk/tools/AppSec/protectedmode.html>.

    </div>

</div>

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N4013D}How to do a silent installation {#how-to-do-a-silent-installation .title style="clear: both"}
------------------------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   CDS supports silent installation. To perform a silent installation
    the cds-x.y-z.silent.properties file must be in the same directory
    of your installation file. The following lists the properties which
    can set.

    ``` {.programlisting}
    # Where to install Common DocBook Style (default value is C:\Program Files\cds-1.5-1)
    inst.dir=C:\Program Files\cds-1.5-1
    # Startup menu name (default value - Common DocBook Style 1.5-1)
    startup.menu.name=Common DocBook Style 1.5-1
    # Path to local java installation (obligate - has no default value)
    jdk.dir=C:\Program Files\Java\jdk1.8.0_77
    # Create quick lanch icon (on/off)
    create.quick.launch.icon=off
    # Create start menu entry (on/off)
    create.start.menu.entry=on
    # Create desktop icon (on/off)
    create.desktop.icon=off
    # Create pin to taskbar icon (on/off)
    create.pin.to.taskbar=off
    ```

    Use the following command at the installation directory to do silent
    uninstallation.

    ``` {.programlisting}
    > uninstall /silent
    ```

</div>

</div>

</div>

<div class="chapter">

<div class="titlepage">

<div>

<div>

</div>

</div>

</div>

<div class="toc">

**Contents**

[[How to use CDS in your projects follows the standard PDF document
layout](#N40159)]{.sect1}

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N40159}How to use CDS in your projects follows the standard PDF document layout {#how-to-use-cds-in-your-projects-follows-the-standard-pdf-document-layout .title style="clear: both"}
-----------------------------------------------------------------------------------

</div>

</div>

</div>

You can copy docbook-xsl-fo component to your projects.

<div class="orderedlist">

1.  Copy docbook-xsl-fo to tools folder of your projects. The component
    must be in the same docbook component level.

    ``` {.programlisting}
    txx
    --/tools
    ----/docbook-dtd
    ----/docbook-xsl
    ----/docbook-xsl-fo
    ```

2.  Preapre the XML document that transform to your specify format.

3.  Input &lt;?coverdetail ?&gt; special tag in &lt;title/&gt; for the
    title of you document.

    ``` {.programlisting}
    ...

    <title><replaceable><?coverdetail ?></replaceable></title>

    ...
    ```

4.  Prepare your build scripts, we must transform XML document to FO
    format and then transform the FO to PDF format.

5.  Prepare your template images. We define three images for our
    template, TitlePage, Header and Footer. All of them must be in the
    specific path ("images/templates") when transformation from FO into
    PDF.

    ``` {.programlisting}
    /images
    --/templates
    ----/titlepage.jpg
    ----/header.jpg
    ----/footer.jpg
    /txx-doc.fo
    ```

    You can use them in difference path by set the parameters.

    ``` {.programlisting}
    -param title.image.filename "<your title image path>"

    -param header.image.filename "<your header image path>"

    -param footer.image.filename "<your footer logo image path>"
    ```

    <div class="note" style="margin-left: 0.5in; margin-right: 0.5in;">

    ### Note {#note-1 .title}

    If you don not set the parameters, the images should be in the
    default folder, like templates.

    </div>

6.  The example for transformation a XML document into FO format. For
    more information please see on
    [Xalan-Java](http://xalan.apache.org/){.ulink} and
    [Docbook](http://docbook.org/){.ulink} homepage.

    ``` {.programlisting}
    ...

    <java classname="org.apache.xalan.xslt.Process" classpathref="xalan-classpath" 
       fork="true" dir="${tmp.dir}">
       <arg line="-param section.autolabel 1" />
       <arg line="-param section.label.includes.component.label 1" />
       <arg line="-param section.autolabel.max.depth 8" />
       <arg line="-param body.start.indent 0pt" />
       <arg line="-param ulink.footnotes 1" />
       <arg line="-param paper.type A4" />
       <arg line="-param html.stylesheet html.css" />
       <arg line="-out ${docbook.name}.fo" />
       <arg line="-in ${docbook.name}.xml" />
       <arg line="-xsl ${tools.dir}/docbook-xsl-fo/docbookx.xsl" />
    </java>

    ...
    ```

7.  The example for transformation into PDF.

    ``` {.programlisting}
    ...

    <java classname="org.apache.fop.cli.Main" classpathref="fop-classpath"
       fork="true" dir="${tmp.dir}">
       <arg line="-c ${basedir}/resources/userconfig.xml" />
       <arg line="${docbook.name}.fo ${docbook.name}.pdf" />
    </java>

    ...
    ```

8.  Finally you will get the output format.

</div>

</div>

</div>

<div class="chapter">

<div class="titlepage">

<div>

<div>

</div>

</div>

</div>

<div class="toc">

**Contents**

[[Prerequisites](#N401C9)]{.sect1}
[[Preparing the build environment](#N401DB)]{.sect1}
[[Compiling and building](#N401F4)]{.sect1}
[[Packaging distributions](#N40203)]{.sect1}

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N401C9}Prerequisites {#prerequisites-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   [Java Development Kit
    (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html){.ulink}
    version 8 for Windows x64

</div>

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N401DB}Preparing the build environment {#preparing-the-build-environment .title style="clear: both"}
------------------------------------------

</div>

</div>

</div>

Execute the configure script from the root directory of the project
source. Specific JAVA version can be set for building (different from
the one registered with your system) by executing:

[*configure -jdkhome %JAVA\_HOME%*]{.emphasis}

(Where JAVA\_HOME is the path to your Java installation.)

Possible parameters for the configure script are:

``` {.programlisting}
configure              - Creates the build.properties file with default values 
                         for all possible parameters. It can work only if there is 
                         a default "JAVA_HOME" registered with the system.
configure -help        - Displays the Help Information.
configure -buildid     - Sets the build id for the project.
configure -appname     - Sets the short application name for the project.
configure -appfullname - Sets the full application name for the project.
configure -version     - Sets the version number for the project.
configure -release     - Sets the release number for the project.
configure -instdir     - Sets the location of the installation directory 
                         used when executing the make script with the install 
                         target specified.
configure -jdkhome     - Sets the "JAVA HOME" location of Java to be used to 
                         compile the project.

Multiple parameters can be specified at once, for example:

          configure [-version version_tag] [-release release_tag] [-jdkhome jdk_home]
          configure -version 1.5 -release 1 -jdkhome C:/jdk_home
```

The configure script will create/change the build.properties file based
on parameters provided. This file can also be manually changed to adjust
your environment/parameters for building the project from the sources.

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N401F4}Compiling and building {#compiling-and-building .title style="clear: both"}
---------------------------------

</div>

</div>

</div>

Execute the make script with the buildAll target from the root directory
of project source. When the building process finishes, the project
binaries will be in output/cds-\[version\]-\[release\] folder.

Possible build targets for the make script are:

``` {.programlisting}
make                     - Displays the Help Information.
make help                - Displays the Help Information.
make buildAll            - Builds and configures cds with documentation.
make buildNoDoc          - Builds and configures cds without documentation.
make buildDoc            - Builds documentation only.
make clean               - Removes the output and the distributions folder 
                           (in order to start a new compilation from scratch)
make debug               - Builds cds JAR file(s) with included debug information.
make distributions       - Builds and configures cds with all documentations and 
                           creates distributions package.
make install             - Installs and configures cds into directory defined 
                           by parameter install.dir in the build.properties file.
                           Which can be set by using command: 
                           configure -instdir PATH_TO_DIR. (execute only 'make buildAll').
```

</div>

<div class="sect1">

<div class="titlepage">

<div>

<div>

[]{#N40203}Packaging distributions {#packaging-distributions .title style="clear: both"}
----------------------------------

</div>

</div>

</div>

Assuming that the environment is already configured as described
previously, to create the project distribution packages, execute:

``` {.programlisting}
make distributions
```

When the building process finishes, the distributions folder will be
created in the root directory of the project source containing the
appropriate OS specific binary distributions.

On Windows, to have the resulting '.exe' file automatically signed, the
file called 'sign.properties' should be placed in the root directory of
the projects source with the following properties:

``` {.programlisting}
sign.privatekey - absolute path to the private key used for signing.
sign.pwd        - password for signing.
```

Example of the 'sign.properties' file:

``` {.programlisting}
sign.privatekey=D:/signtool/privatekey.pfx
sign.pwd=<SIGN_PASSWORD>
```

</div>

</div>

<div class="chapter">

<div class="titlepage">

<div>

<div>

</div>

</div>

</div>

<div class="toc">

**Contents**

[[Release 1.5-1](#N40224)]{.section}
[[Release 1.4-1](#N40233)]{.section}
[[Release 1.3-1](#N4024B)]{.section}
[[Release 1.2-1](#N4025A)]{.section}
[[Release 1.1-1](#N40275)]{.section}
[[Release 1.0-1](#N40284)]{.section}

</div>

<div class="section">

<div class="titlepage">

<div>

<div>

[]{#N40224}Release 1.5-1 {#release-1.5-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   Update version.

</div>

</div>

<div class="section">

<div class="titlepage">

<div>

<div>

[]{#N40233}Release 1.4-1 {#release-1.4-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

For this release, the following items were updated and/ or added:.

<div class="itemizedlist">

-   Fixed error occurred when build the project with base directory
    which have white space.

-   Update installation.

</div>

</div>

<div class="section">

<div class="titlepage">

<div>

<div>

[]{#N4024B}Release 1.3-1 {#release-1.3-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   Support FOP 2.0 and font configuration.

</div>

</div>

<div class="section">

<div class="titlepage">

<div>

<div>

[]{#N4025A}Release 1.2-1 {#release-1.2-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   Created the setup file - An executable file which is created to
    install the application, just follow the steps.

-   Support for silent installation.

-   Used the new GrECo signing certificate.

</div>

</div>

<div class="section">

<div class="titlepage">

<div>

<div>

[]{#N40275}Release 1.1-1 {#release-1.1-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   Support for Java Development Kit (JDK) version 8 Update 60.

</div>

</div>

<div class="section">

<div class="titlepage">

<div>

<div>

[]{#N40284}Release 1.0-1 {#release-1.0-1 .title style="clear: both"}
------------------------

</div>

</div>

</div>

<div class="itemizedlist">

-   Initial project.

</div>

</div>

</div>

<div class="appendix">

<div class="titlepage">

<div>

<div>

</div>

</div>

</div>

``` {.programlisting}
                GNU Free Documentation License
                 Version 1.3, 3 November 2008


 Copyright (C) 2000, 2001, 2002, 2007, 2008 Free Software Foundation, Inc.
     <http://fsf.org/>
 Everyone is permitted to copy and distribute verbatim copies
 of this license document, but changing it is not allowed.

0. PREAMBLE

The purpose of this License is to make a manual, textbook, or other
functional and useful document "free" in the sense of freedom: to
assure everyone the effective freedom to copy and redistribute it,
with or without modifying it, either commercially or noncommercially.
Secondarily, this License preserves for the author and publisher a way
to get credit for their work, while not being considered responsible
for modifications made by others.

This License is a kind of "copyleft", which means that derivative
works of the document must themselves be free in the same sense.  It
complements the GNU General Public License, which is a copyleft
license designed for free software.

We have designed this License in order to use it for manuals for free
software, because free software needs free documentation: a free
program should come with manuals providing the same freedoms that the
software does.  But this License is not limited to software manuals;
it can be used for any textual work, regardless of subject matter or
whether it is published as a printed book.  We recommend this License
principally for works whose purpose is instruction or reference.


1. APPLICABILITY AND DEFINITIONS

This License applies to any manual or other work, in any medium, that
contains a notice placed by the copyright holder saying it can be
distributed under the terms of this License.  Such a notice grants a
world-wide, royalty-free license, unlimited in duration, to use that
work under the conditions stated herein.  The "Document", below,
refers to any such manual or work.  Any member of the public is a
licensee, and is addressed as "you".  You accept the license if you
copy, modify or distribute the work in a way requiring permission
under copyright law.

A "Modified Version" of the Document means any work containing the
Document or a portion of it, either copied verbatim, or with
modifications and/or translated into another language.

A "Secondary Section" is a named appendix or a front-matter section of
the Document that deals exclusively with the relationship of the
publishers or authors of the Document to the Document's overall
subject (or to related matters) and contains nothing that could fall
directly within that overall subject.  (Thus, if the Document is in
part a textbook of mathematics, a Secondary Section may not explain
any mathematics.)  The relationship could be a matter of historical
connection with the subject or with related matters, or of legal,
commercial, philosophical, ethical or political position regarding
them.

The "Invariant Sections" are certain Secondary Sections whose titles
are designated, as being those of Invariant Sections, in the notice
that says that the Document is released under this License.  If a
section does not fit the above definition of Secondary then it is not
allowed to be designated as Invariant.  The Document may contain zero
Invariant Sections.  If the Document does not identify any Invariant
Sections then there are none.

The "Cover Texts" are certain short passages of text that are listed,
as Front-Cover Texts or Back-Cover Texts, in the notice that says that
the Document is released under this License.  A Front-Cover Text may
be at most 5 words, and a Back-Cover Text may be at most 25 words.

A "Transparent" copy of the Document means a machine-readable copy,
represented in a format whose specification is available to the
general public, that is suitable for revising the document
straightforwardly with generic text editors or (for images composed of
pixels) generic paint programs or (for drawings) some widely available
drawing editor, and that is suitable for input to text formatters or
for automatic translation to a variety of formats suitable for input
to text formatters.  A copy made in an otherwise Transparent file
format whose markup, or absence of markup, has been arranged to thwart
or discourage subsequent modification by readers is not Transparent.
An image format is not Transparent if used for any substantial amount
of text.  A copy that is not "Transparent" is called "Opaque".

Examples of suitable formats for Transparent copies include plain
ASCII without markup, Texinfo input format, LaTeX input format, SGML
or XML using a publicly available DTD, and standard-conforming simple
HTML, PostScript or PDF designed for human modification.  Examples of
transparent image formats include PNG, XCF and JPG.  Opaque formats
include proprietary formats that can be read and edited only by
proprietary word processors, SGML or XML for which the DTD and/or
processing tools are not generally available, and the
machine-generated HTML, PostScript or PDF produced by some word
processors for output purposes only.

The "Title Page" means, for a printed book, the title page itself,
plus such following pages as are needed to hold, legibly, the material
this License requires to appear in the title page.  For works in
formats which do not have any title page as such, "Title Page" means
the text near the most prominent appearance of the work's title,
preceding the beginning of the body of the text.

The "publisher" means any person or entity that distributes copies of
the Document to the public.

A section "Entitled XYZ" means a named subunit of the Document whose
title either is precisely XYZ or contains XYZ in parentheses following
text that translates XYZ in another language.  (Here XYZ stands for a
specific section name mentioned below, such as "Acknowledgements",
"Dedications", "Endorsements", or "History".)  To "Preserve the Title"
of such a section when you modify the Document means that it remains a
section "Entitled XYZ" according to this definition.

The Document may include Warranty Disclaimers next to the notice which
states that this License applies to the Document.  These Warranty
Disclaimers are considered to be included by reference in this
License, but only as regards disclaiming warranties: any other
implication that these Warranty Disclaimers may have is void and has
no effect on the meaning of this License.

2. VERBATIM COPYING

You may copy and distribute the Document in any medium, either
commercially or noncommercially, provided that this License, the
copyright notices, and the license notice saying this License applies
to the Document are reproduced in all copies, and that you add no
other conditions whatsoever to those of this License.  You may not use
technical measures to obstruct or control the reading or further
copying of the copies you make or distribute.  However, you may accept
compensation in exchange for copies.  If you distribute a large enough
number of copies you must also follow the conditions in section 3.

You may also lend copies, under the same conditions stated above, and
you may publicly display copies.


3. COPYING IN QUANTITY

If you publish printed copies (or copies in media that commonly have
printed covers) of the Document, numbering more than 100, and the
Document's license notice requires Cover Texts, you must enclose the
copies in covers that carry, clearly and legibly, all these Cover
Texts: Front-Cover Texts on the front cover, and Back-Cover Texts on
the back cover.  Both covers must also clearly and legibly identify
you as the publisher of these copies.  The front cover must present
the full title with all words of the title equally prominent and
visible.  You may add other material on the covers in addition.
Copying with changes limited to the covers, as long as they preserve
the title of the Document and satisfy these conditions, can be treated
as verbatim copying in other respects.

If the required texts for either cover are too voluminous to fit
legibly, you should put the first ones listed (as many as fit
reasonably) on the actual cover, and continue the rest onto adjacent
pages.

If you publish or distribute Opaque copies of the Document numbering
more than 100, you must either include a machine-readable Transparent
copy along with each Opaque copy, or state in or with each Opaque copy
a computer-network location from which the general network-using
public has access to download using public-standard network protocols
a complete Transparent copy of the Document, free of added material.
If you use the latter option, you must take reasonably prudent steps,
when you begin distribution of Opaque copies in quantity, to ensure
that this Transparent copy will remain thus accessible at the stated
location until at least one year after the last time you distribute an
Opaque copy (directly or through your agents or retailers) of that
edition to the public.

It is requested, but not required, that you contact the authors of the
Document well before redistributing any large number of copies, to
give them a chance to provide you with an updated version of the
Document.


4. MODIFICATIONS

You may copy and distribute a Modified Version of the Document under
the conditions of sections 2 and 3 above, provided that you release
the Modified Version under precisely this License, with the Modified
Version filling the role of the Document, thus licensing distribution
and modification of the Modified Version to whoever possesses a copy
of it.  In addition, you must do these things in the Modified Version:

A. Use in the Title Page (and on the covers, if any) a title distinct
   from that of the Document, and from those of previous versions
   (which should, if there were any, be listed in the History section
   of the Document).  You may use the same title as a previous version
   if the original publisher of that version gives permission.
B. List on the Title Page, as authors, one or more persons or entities
   responsible for authorship of the modifications in the Modified
   Version, together with at least five of the principal authors of the
   Document (all of its principal authors, if it has fewer than five),
   unless they release you from this requirement.
C. State on the Title page the name of the publisher of the
   Modified Version, as the publisher.
D. Preserve all the copyright notices of the Document.
E. Add an appropriate copyright notice for your modifications
   adjacent to the other copyright notices.
F. Include, immediately after the copyright notices, a license notice
   giving the public permission to use the Modified Version under the
   terms of this License, in the form shown in the Addendum below.
G. Preserve in that license notice the full lists of Invariant Sections
   and required Cover Texts given in the Document's license notice.
H. Include an unaltered copy of this License.
I. Preserve the section Entitled "History", Preserve its Title, and add
   to it an item stating at least the title, year, new authors, and
   publisher of the Modified Version as given on the Title Page.  If
   there is no section Entitled "History" in the Document, create one
   stating the title, year, authors, and publisher of the Document as
   given on its Title Page, then add an item describing the Modified
   Version as stated in the previous sentence.
J. Preserve the network location, if any, given in the Document for
   public access to a Transparent copy of the Document, and likewise
   the network locations given in the Document for previous versions
   it was based on.  These may be placed in the "History" section.
   You may omit a network location for a work that was published at
   least four years before the Document itself, or if the original
   publisher of the version it refers to gives permission.
K. For any section Entitled "Acknowledgements" or "Dedications",
   Preserve the Title of the section, and preserve in the section all
   the substance and tone of each of the contributor acknowledgements
   and/or dedications given therein.
L. Preserve all the Invariant Sections of the Document,
   unaltered in their text and in their titles.  Section numbers
   or the equivalent are not considered part of the section titles.
M. Delete any section Entitled "Endorsements".  Such a section
   may not be included in the Modified Version.
N. Do not retitle any existing section to be Entitled "Endorsements"
   or to conflict in title with any Invariant Section.
O. Preserve any Warranty Disclaimers.

If the Modified Version includes new front-matter sections or
appendices that qualify as Secondary Sections and contain no material
copied from the Document, you may at your option designate some or all
of these sections as invariant.  To do this, add their titles to the
list of Invariant Sections in the Modified Version's license notice.
These titles must be distinct from any other section titles.

You may add a section Entitled "Endorsements", provided it contains
nothing but endorsements of your Modified Version by various
parties--for example, statements of peer review or that the text has
been approved by an organization as the authoritative definition of a
standard.

You may add a passage of up to five words as a Front-Cover Text, and a
passage of up to 25 words as a Back-Cover Text, to the end of the list
of Cover Texts in the Modified Version.  Only one passage of
Front-Cover Text and one of Back-Cover Text may be added by (or
through arrangements made by) any one entity.  If the Document already
includes a cover text for the same cover, previously added by you or
by arrangement made by the same entity you are acting on behalf of,
you may not add another; but you may replace the old one, on explicit
permission from the previous publisher that added the old one.

The author(s) and publisher(s) of the Document do not by this License
give permission to use their names for publicity for or to assert or
imply endorsement of any Modified Version.


5. COMBINING DOCUMENTS

You may combine the Document with other documents released under this
License, under the terms defined in section 4 above for modified
versions, provided that you include in the combination all of the
Invariant Sections of all of the original documents, unmodified, and
list them all as Invariant Sections of your combined work in its
license notice, and that you preserve all their Warranty Disclaimers.

The combined work need only contain one copy of this License, and
multiple identical Invariant Sections may be replaced with a single
copy.  If there are multiple Invariant Sections with the same name but
different contents, make the title of each such section unique by
adding at the end of it, in parentheses, the name of the original
author or publisher of that section if known, or else a unique number.
Make the same adjustment to the section titles in the list of
Invariant Sections in the license notice of the combined work.

In the combination, you must combine any sections Entitled "History"
in the various original documents, forming one section Entitled
"History"; likewise combine any sections Entitled "Acknowledgements",
and any sections Entitled "Dedications".  You must delete all sections
Entitled "Endorsements".


6. COLLECTIONS OF DOCUMENTS

You may make a collection consisting of the Document and other
documents released under this License, and replace the individual
copies of this License in the various documents with a single copy
that is included in the collection, provided that you follow the rules
of this License for verbatim copying of each of the documents in all
other respects.

You may extract a single document from such a collection, and
distribute it individually under this License, provided you insert a
copy of this License into the extracted document, and follow this
License in all other respects regarding verbatim copying of that
document.


7. AGGREGATION WITH INDEPENDENT WORKS

A compilation of the Document or its derivatives with other separate
and independent documents or works, in or on a volume of a storage or
distribution medium, is called an "aggregate" if the copyright
resulting from the compilation is not used to limit the legal rights
of the compilation's users beyond what the individual works permit.
When the Document is included in an aggregate, this License does not
apply to the other works in the aggregate which are not themselves
derivative works of the Document.

If the Cover Text requirement of section 3 is applicable to these
copies of the Document, then if the Document is less than one half of
the entire aggregate, the Document's Cover Texts may be placed on
covers that bracket the Document within the aggregate, or the
electronic equivalent of covers if the Document is in electronic form.
Otherwise they must appear on printed covers that bracket the whole
aggregate.


8. TRANSLATION

Translation is considered a kind of modification, so you may
distribute translations of the Document under the terms of section 4.
Replacing Invariant Sections with translations requires special
permission from their copyright holders, but you may include
translations of some or all Invariant Sections in addition to the
original versions of these Invariant Sections.  You may include a
translation of this License, and all the license notices in the
Document, and any Warranty Disclaimers, provided that you also include
the original English version of this License and the original versions
of those notices and disclaimers.  In case of a disagreement between
the translation and the original version of this License or a notice
or disclaimer, the original version will prevail.

If a section in the Document is Entitled "Acknowledgements",
"Dedications", or "History", the requirement (section 4) to Preserve
its Title (section 1) will typically require changing the actual
title.


9. TERMINATION

You may not copy, modify, sublicense, or distribute the Document
except as expressly provided under this License.  Any attempt
otherwise to copy, modify, sublicense, or distribute it is void, and
will automatically terminate your rights under this License.

However, if you cease all violation of this License, then your license
from a particular copyright holder is reinstated (a) provisionally,
unless and until the copyright holder explicitly and finally
terminates your license, and (b) permanently, if the copyright holder
fails to notify you of the violation by some reasonable means prior to
60 days after the cessation.

Moreover, your license from a particular copyright holder is
reinstated permanently if the copyright holder notifies you of the
violation by some reasonable means, this is the first time you have
received notice of violation of this License (for any work) from that
copyright holder, and you cure the violation prior to 30 days after
your receipt of the notice.

Termination of your rights under this section does not terminate the
licenses of parties who have received copies or rights from you under
this License.  If your rights have been terminated and not permanently
reinstated, receipt of a copy of some or all of the same material does
not give you any rights to use it.


10. FUTURE REVISIONS OF THIS LICENSE

The Free Software Foundation may publish new, revised versions of the
GNU Free Documentation License from time to time.  Such new versions
will be similar in spirit to the present version, but may differ in
detail to address new problems or concerns.  See
http://www.gnu.org/copyleft/.

Each version of the License is given a distinguishing version number.
If the Document specifies that a particular numbered version of this
License "or any later version" applies to it, you have the option of
following the terms and conditions either of that specified version or
of any later version that has been published (not as a draft) by the
Free Software Foundation.  If the Document does not specify a version
number of this License, you may choose any version ever published (not
as a draft) by the Free Software Foundation.  If the Document
specifies that a proxy can decide which future versions of this
License can be used, that proxy's public statement of acceptance of a
version permanently authorizes you to choose that version for the
Document.

11. RELICENSING

"Massive Multiauthor Collaboration Site" (or "MMC Site") means any
World Wide Web server that publishes copyrightable works and also
provides prominent facilities for anybody to edit those works.  A
public wiki that anybody can edit is an example of such a server.  A
"Massive Multiauthor Collaboration" (or "MMC") contained in the site
means any set of copyrightable works thus published on the MMC site.

"CC-BY-SA" means the Creative Commons Attribution-Share Alike 3.0 
license published by Creative Commons Corporation, a not-for-profit 
corporation with a principal place of business in San Francisco, 
California, as well as future copyleft versions of that license 
published by that same organization.

"Incorporate" means to publish or republish a Document, in whole or in 
part, as part of another Document.

An MMC is "eligible for relicensing" if it is licensed under this 
License, and if all works that were first published under this License 
somewhere other than this MMC, and subsequently incorporated in whole or 
in part into the MMC, (1) had no cover texts or invariant sections, and 
(2) were thus incorporated prior to November 1, 2008.

The operator of an MMC Site may republish an MMC contained in the site
under CC-BY-SA on the same site at any time before August 1, 2009,
provided the MMC is eligible for relicensing.
```

</div>

<div class="colophon">

Together Teamsolutions Co., Ltd.

<div class="address">

\
  [330/30 Moo 12 Pratamnak Soi 5]{.otheraddr}\
      [Nongprue Banglamung Pattaya]{.otheraddr}\
      [20260 Chonburi Thailand]{.otheraddr}\
      [Tel. +66 38 252802]{.phone}\
      [Fax +43 720 347872]{.fax}\
      `<office@togetherteam.co.th>`{.email}\
      [www.togetherteam.co.th](www.togetherteam.co.th){.ulink}\
    

</div>

</div>

</div>
