+ Close/move remaining tickets in JIRA
+ Create release ticket in JIRA
+ Changelog updated? (`readme.md`, `readme.txt`, `notice.txt`)
+ Update Spring Data Commons version reference to latest release
+ Update to latest Spring Data Build version
+ Link current revision of core repository documentation
+ Remove snapshot repos and make sure only the libs-release release repo stays in the pom
+ Release through Bamboo
+ Promote to Nexus (for GA releases only)
+ Close staging repository in Nexus (for GA releases only)
+ Pull release commits and tags
+ Checkout release tag
  + Build reference documentation, JavaDoc and static resources (`mvn clean deploy -Pdistribute,(release|milestone)`)
+ Write release announcement on springsource.org
+ Write release announcement to dev mailing list
+ Tweet, Google+, Facebook