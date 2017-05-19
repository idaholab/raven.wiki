This page is to record results of testing raven with various configurations.
See also #374 for results files
### Raw results @cogljj 

1. Fedora Parallel
   * _Date_: 2015-dec-8
   * _OS_ : Fedora 23
   * _RAVEN Method_: Parallel Directories
   * _Library Method_: Linux dnf
   * _uname -a_: Linux inl426935 4.2.6-301.fc23.x86_64 #1 SMP Fri Nov 20 22:22:41 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux
   * _Comments_: Partial Pass, some of the RAVEN C++ tests exodiff


|OS | RAVEN Method | Library Method | Tester |  uname -a | Comments | Date(s) |
|---|--------------|----------------|--------|-----------|----------|---------|
|Fedora 23| Parallel Directories | Linux dnf | @cogljj |Linux inl426935 4.2.6-301.fc23.x86_64 #1 SMP Fri Nov 20 22:22:41 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux | Partial Pass, some of the RAVEN C++ tests exodiff | 2015-dec-8 |
|OSX 10.10.3 |Parallel Directories AND Git Submodule AND RAVEN whole devel AND Source Code Tarball | Miniconda with MOOSE | @wangc | Darwin fn602207 14.3.0 Darwin Kernel Version 14.3.0: Mon Mar 23 11:59:05 PDT 2015; root:xnu-2782.20.48~5/RELEASE_X86_64 x86_64 | Everything works | 2015-dec-9|
|OSX 10.10.3 |RAVEN Whole 2015 july stable branch | ? | @wangc | Darwin fn602207 14.3.0 Darwin Kernel Version 14.3.0: Mon Mar 23 11:59:05 PDT 2015; root:xnu-2782.20.48~5/RELEASE_X86_64 x86_64 | Failed tests with KeyError CrowPython because of problems with branch | 2015-dec-9|
|OSX 10.10.3 |RAVEN Complete| RAVEN Complete | @wangc | Darwin fn602207 14.3.0 Darwin Kernel Version 14.3.0: Mon Mar 23 11:59:05 PDT 2015; root:xnu-2782.20.48~5/RELEASE_X86_64 x86_64 | Everything works | 2015-dec-9|
|OSX Yosemite|Git Submodule | MOOSE Miniconda | @epinas | Darwin fn603915 14.4.0 Darwin Kernel Version 14.4.0: Thu May 28 11:35:04 PDT 2015; root:xnu-2782.30.5~1/RELEASE_X86_64 x86_64 | Everything works | 2015-dec-10 |
|Ubuntu 14.04|Source Code Tarball 12|Manual Install| @paric | ? | Everything works | 2015-dec-10 |
|OSX 10.11.2 |Parallel Directories |RAVEN Miniconda |@talbpaul |Darwin inl414670.local 15.2.0 Darwin Kernel Version 15.2.0: Fri Nov 13 19:56:56 PST 2015; root:xnu-3248.20.55~2/RELEASE_X86_64 x86_64 |Had to reload terminal, all works otherwise| 2015 Dec. 14 |
|OSX 10.11.2 |Whole Package |Whole Package |@jougcj |Darwin tests-Mac-Pro.local 15.2.0 Darwin Kernel Version 15.2.0: Fri Nov 13 19:56:56 PST 2015; root:xnu-3248.20.55~2/RELEASE_X86_64 x86_64 |Had to use sudo (else : permission denied); Everything passed| 2015 Dec. 16 |
|OSX 10.11.2 |Raven developer |Moose Miniconda/ miniconda package |@jougcj |Darwin tests-Mac-Pro.local 15.2.0 Darwin Kernel Version 15.2.0: Fri Nov 13 19:56:56 PST 2015; root:xnu-3248.20.55~2/RELEASE_X86_64 x86_64 |Everything works| 2015 Dec. 15 |
|OSX 10.11.2 |Devel Branch |Manual Install |@jougcj |Darwin tests-Mac-Pro.local 15.2.0 Darwin Kernel Version 15.2.0: Fri Nov 13 19:56:56 PST 2015; root:xnu-3248.20.55~2/RELEASE_X86_64 x86_64 |Error : Swig library is missing | 2015 Dec. 16 |
|Fedora 22|Submodule|Linux dnf|@cogljj|Linux localhost.localdomain 4.3.4-200.fc22.x86_64 #1 SMP Mon Jan 25 13:37:15 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux|RAVEN framework passed|2016 Mar 16|
|Fedora 23|Submodule|Linux dnf|@cogljj|Linux localhost.localdomain 4.3.3-300.fc23.x86_64 #1 SMP Tue Jan 5 23:31:01 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux|RAVEN framework passed|2016 Mar 16|
|Ubuntu 15.10|Raven whole|Linux apt-get|@cogljj|Linux jjc-Standard-PC-i440FX-PIIX-1996 4.2.0-16-generic #19-Ubuntu SMP Thu Oct 8 15:35:06 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux|RAVEN framework passed|2016 Mar 16|
|Ubuntu 14.04|Submodule|Linux apt-get|@cogljj|Linux jjc-Standard-PC-i440FX-PIIX-1996 3.13.0-76-generic #120-Ubuntu SMP Mon Jan 18 15:59:10 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux|RAVEN framework passed|2016 Mar 16|

