# Repository Structure

## Open-Source Repositories

### [perm](https://github.com/cloudfoundry-incubator/perm)

This repo contains the main code base of the project, including **server code**, **protocol buffers**, the **go client**, and the **monitor**.

### [perm-release](https://github.com/cloudfoundry-incubator/perm-release)

This repo is Perm's **bosh release**. It contains configuration for all relevant bosh jobs and errands.

Additionally, it contains the source code for programs that are Perm-related but specific to the Cloud Foundry use case, such as **migration tools** for other Cloud Foundry components.

### [perm-ci](https://github.com/cloudfoundry-incubator/perm-ci)

This repo contains configuration for Perm's Concourse pipelines and tasks, as well as the Perm Docker images.

### [perm-rb](https://github.com/cloudfoundry-incubator/perm-rb)

This repo contains Perm's **ruby client**.

## Closed-Source Repositories

### [perm-deployments](https://github.com/pivotal-cf/perm-deployments)

This is mostly used for storing Concourse pool state, e.g., for our active bosh-lites.

### [perm-pws-ci](https://github.com/pivotal-cf/perm-pws-ci)

This contains our pipelines for deploying Perm to PWS.

### [perm-dotfiles](https://github.com/pivotal-cf/perm-dotfiles)

This repo contains the files and instructions for a new perm workspace.
