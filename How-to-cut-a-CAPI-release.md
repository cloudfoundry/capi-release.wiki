1. Make sure we're ready to release
   1. Any outstanding bugs/issue before we can release
   1. Are all the [blobstore fanout](https://ci.cake.capi.land/teams/main/pipelines/capi?group=blobstore-fanout) tests green?
1. Ship it in CI: 
   1. Log in to https://ci.cake.capi.land/teams/main/pipelines/capi?group=ship-it
   1. Unpause "ship-it" job
   1. Run "ship-it" job
   1. Wait for the pipeline to complete
   1. Pause "ship-it" job
1. Get the release notes
   1. Currently we have to manually collect release notes. You can look at https://github.com/cloudfoundry/capi-release/compare/1.121.0...1.122.0 (replace 1.122.0 with the release the ship-it job created and 1.121.0 with the previous release) to see capi-release changes.  
   1. This won’t fully capture changes to cloud_controller_ng or other submodules. It will tell you what submodules you need to look at, however.  E.g. a commit that says “Bump src/code.cloudfoundry.org/tps” will tell you to look at the TPS commits
   1. Looking at the details of a ‘Bump [submodule]’ commit will hopefully provide the relevant commit messages, PR, or Issue number for the release notes
1. Fill out the release and ship it
   1. The ship-it pipeline should have created a draft github release
   1. Paste in the release notes into the relevant sections in the release draft
   1. Add any Highlights to the top of the release notes
   1. Link any relevant github issues/PRs at the bottom of the release notes
   1. Any other wordsmithing to make the release shine 💎
   1. Publish the release

1. Tell folks you shipped it 
   1. Announce in #capi 
   1. people who might've been waiting on the release
   1. etc
1. Follow up
   1. Close any open github issues that were resolved by the release
   1. If there were any changes to the V2 docs, push the V2 docs app. (currently hosted by VMware, talk to VMware CAPI team)
