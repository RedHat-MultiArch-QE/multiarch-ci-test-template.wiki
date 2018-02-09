# Getting Started
The only current Jenkins [instance](https://multiarch-qe-jenkins.rhev-ci-vms.eng.rdu2.redhat.com) equipped with the tools and configuration capable of running this test template is internal to RedHat. This guide assumes that you have admin access to this enviroment, or have been able to set up an equivalent environment with the [Multi-Arch CI Provisioner](https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner) installed.

## Getting Access to a Testing Environment
1. If you are a RedHat employee, you can file a ticket to get access to the [Multi-Arch QE Jenkins environment](https://multiarch-qe-jenkins.rhev-ci-vms.eng.rdu2.redhat.com).
2. If you are trying to set up your own multi-arch capable testing system, you'll want to start by following the instructions to set up or integrate into your environment the [Multi-Arch QE Provisioner](https://github.com/RedHat-MultiArch-QE/multiarch-ci-provisioner/wiki/Home).

## Forking the Template
1. In the github UI, fork this project.
![Forking on Github](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/fork.png)

## Creating Your Own Jenkins Job
1. Log in to [Multi-Arch QE Jenkins](https://multiarch-qe-aos-jenkins.rhev-ci-vms.eng.rdu2.redhat.com).
![Logging in to Jenkins](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/login.png)

2. Navigate to your teams directory. You may need a create a directory for your team if one does not already exist.
![Navigating to Team's Directory](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/teamdir.png)

3. Select `new item`.
![Creating a New Item](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/newitem.png)

4. Name your test. I recommend keeping the name lowercase and using dashes as delimiters between words, since the test name will be used as a directory name when it is run, and special characters have been known to cause problems because of this.
![Naming Your Test](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/testname.png)

4. For pipeline type, select `Multi-Branch Pipeline`.
![Multi-Branch Pipeline](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/multibranchpipeline.png)

5. Select `OK` at the bottom of the page.

6. Under `Branch Sources` select `Add source->Github`.
![Adding Github Branch Source](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/branchsource.png)

6. In the new `Branch Sources->Git` section, fill in the `Project Repository` filed with the Github URL of your fork of this project.
![Jenkinsfile Configuration](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/jenkinsfileconfig.png)

7. Hit `Save`. This should scan the repo for branches and kickoff builds for each branch. Since you cloned the template, the only branch should be master.
![Expected Auto-Run Output](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/expectedoutput.png)
 
8. The test will be run automatically with the default build parameters, so just by waiting for the test to complete you should see the results of the first build just by browsing to the job. The easiest way to visualize the progress of your builds is to select Blue Ocean. From here, you can navigate down to your branches and see the result for each arch. Once completed, you can also retrieve the build artifacts from this view.
![Visualizing with Blue Ocean](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/blueocean.png)
![Blue Ocean Branch View](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/blueoceanbranch.png)
![Blue Ocean Build View](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/blueoceanbuild.png)

## Running the Test
1. To run a the test manually, start by logging in to [Multi-Arch QE Jenkins](https://multiarch-qe-jenkins.rhev-ci-vms.eng.rdu2.redhat.com).
![Logging in to Jenkins](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/login.png)
2. Navigate to the test you want to run.
![Navigating to Team's Directory](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/teamdir.png)
![Selecting Your Job](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/job.png)
![Selecting Your Branch](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/branch.png)
3. In the left panel, select `Build with Parameters`.
![Build With Parameters](https://github.com/RedHat-MultiArch-QE/multiarch-ci-test-template/blob/master/assets/params.png)
4. Specify the `ARCHES` you want to build on. This parameter takes a list of arches delimited by `,`. The supported arches are `x86_64`, `ppc64le`, `aarch64`, and `s390x`.
5. Specify the node to run the test from. This defaults to `master`, but could be a static slave.
6. Click `Build`.