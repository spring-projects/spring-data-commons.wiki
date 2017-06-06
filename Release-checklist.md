
# Release Ticket Format

Type | Pattern | Sample
--- | --- | ---
(**GA**) Final Release | Release `x.x` GA (`${releaseTrain}`) | Release 1.11 GA (Gosling) |
(**SR**) Service Release | Release `x.x.x` (`${releaseTrain}`) | Release 1.11.1 (Gosling) |
(**RC**) Release Candidate | Release `x.x` RC`x` (`${releaseTrain}`) | Release 1.11 RC1 (Gosling) |
(**M**) Milestone | Release `x.x` M`x` (`${releaseTrain}`) | Release 1.11 M1 (Gosling) |

# Commit Message Format

Type | Pattern | Sample
--- | --- | ---
GA, SR, RC, M | `${issue}` - Release version `${version}` (`${train}` `${type}`). | DATACMNS-759 - Release version 1.11.0.RELEASE (Gosling GA). |

# Pre-requisites
+ Have an account on the `docs.spring.io` server (`docs.af.pivotal.io`)
+ Don't have `core.autocrlf` configured in Git (`core.autocrlf=false` is fine too, it's the default)
+ Setup https://github.com/spring-projects/spring-data-dev-tools/ locally

# Checklist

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