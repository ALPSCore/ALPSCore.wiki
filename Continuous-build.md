# Continuous build setup
The [continuous](http://en.wikipedia.org/wiki/Continuous_integration) [build](http://en.wikipedia.org/wiki/Build_automation) is meant to run at every commit, compile and run test on the latest, to get integration problems early.

## Travis CI
[Travis CI](https://travis-ci.org/) is a distributed Continuous Integration service that provides a build system for GitHub-hosted projects. 

## Build environments and dependencies
Travis CI offers Linux Ubuntu and Mac OS images to build jobs. The Linux dependencies are downloaded as APT packages, while for Mac OS we use homebrew (both package managers are provided by TigerCI). Boost and Eigen libraries are downloaded for each build. 

## Master build script
The Travis CI build script [.travis.yml](https://github.com/ALPSCore/ALPSCore/blob/master/.travis.yml) performs three tasks:
* Declare the build matrix (operating systems and build flavors to be used)
* Download and setup prerequisites by running the script located at [common/build/build_prereq.travis.sh](https://github.com/ALPSCore/ALPSCore/blob/master/common/build/build_prereq.travis.sh)
* Run the master build script, located at [common/build/build.travis.sh](https://github.com/ALPSCore/ALPSCore/blob/master/common/build/build.travis.sh)

## Triggering jobs
GitHub automatically initiates Travis CI jobs for each group of commits pushed to GitHub, and at every pull request merge; this way, the tip of every git branch is tested. 
