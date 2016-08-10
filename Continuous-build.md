# Continuous build setup
The [continuous](http://en.wikipedia.org/wiki/Continuous_integration) [build](http://en.wikipedia.org/wiki/Build_automation) is meant to run at every commit, compile and run test on the latest, to get integration problems early.

## Cloudbees
[Cloudbees](http://www.cloudbees.com/) is a commercial company that hosts development infrastructure in the cloud. ALPSCore has a Premium FOSS account there, which includes 5000 hour of build time per month.

## Jenkins
[Jenkins](http://jenkins-ci.org/) is an open source build server, which can schedule build jobs, run tests and keep the build history. [Our instance of Jenkins](https://alpscore.ci.cloudbees.com/) is hosted at Cloudbees (one of the main contributors to development of Jenkins).

## Restart Jenkins
In the event that Jenkins is misbehaving, and before calling support, it may be useful to try to restart it by following this [link](https://alpscore.ci.cloudbees.com/restart)

## Build environments and dependencies
Currently Cloudbees offers two images for the environment to build jobs: fedora and osx. Dependencies like boost and openmpi are built, tarred up and stored in the [webdav repositories on Cloudbees](https://forge.cloudbees.com/a/alpscore). The Linux dependencies are stored on the private repository, as it available as a mounted directory on the Linux systems under /private/alpscore. The OSX dependencies are available in the release repository (the private repository is not mounted) and accessed through unauthenticated wget. Dependencies are untarred in the $HOME directory, and suitable environment variable are set for the master build script to use them.

[A number of jobs](https://alpscore.ci.cloudbees.com/view/Dependencies/) are already setup for the Fedora dependency build. They typically wget the source tarball, build locally, and tar up. The upload step to webdav must be done manually.

## Unit test report
[Google test is configured](http://schneide.wordpress.com/2014/01/27/integrating-googletest-in-cmake-projects-and-jenkins/) to generate xml output for the tests. Jenkins is configured to expect those files to match $repo-root/build.tmp/$modulename/test/$testname.xml. To modify the setup, open the Job, click Configure on the left, go the post-action task, Publish JUnit test result report, Test report XMLs.

## Mac jobs
By default, jobs will run on fedora. To run a job on OSX, when configuring the job, check "Restrict where this project can be run" and put "osx" as a label.

## Master build script
The main jobs are supposed to only do two things:
* Setup the environment (i.e. dependencies and build tools)
* Run the master build script, located in [common/build/build.jenkins.sh](https://github.com/ALPSCore/ALPSCore/blob/master/common/build/build.jenkins.sh)
All the logic of the build should be encoded there, so that it is not scattered in jenkins jobs, where it is not versioned and hard to debug.

## Triggering jobs on commit
Jobs can be setup to run at every commit. To do that, you have to:
* Make sure that github send notification to Jenkins. On the repository, go to Settings/Webhooks/Add webhooks. Put "https://alpscore.ci.cloudbees.com/github-webhook/" as the URL, and select "application/x-www-form-urlencoded". This was already done for the ALPSCore/ALPSCore repository.
* When you select the job, enable "Build when a change is pushed to GitHub"

## E-mail notifications
Each job can be setup to send an e-mail notification if it fails (no e-mail if everything is ok). When you configure the job, Add post-build action/E-mail notification and add the address in the recipients field.