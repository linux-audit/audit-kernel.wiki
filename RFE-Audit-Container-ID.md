# Feature Description

Containers are a userspace concept.  The kernel knows nothing of them.

The Linux audit system needs a way to be able to track the container
provenance of events and actions.  Audit needs the kernel's help to do
this.

Here are the elaborated motivations:

- Filter unwanted, irrelevant or unimportant messages before they fill
  queue so important messages don't get lost.  This is a certification
  requirement.

- Make security claims about containers, require tracking of actions
  within those containers to ensure compliance with established security
  policies.

- Route messages from events to local audit daemon instance or host
  audit daemon instance

- Tried nsIDs, but insufficient for efficient filtering, routing,
  tracking

Since the concept of a container is entirely a userspace concept, a
registration from the userspace container orchestration system initiates
this.  This will define a point in time and a set of resources
associated with a particular container with an audit container
identifier.

_TODO - an overview of the planned feature including the motivation for the change.  What problem are you trying to solve?  Who will benefit from this change?  What is the scope of the problem (and solution)?  Other than the problem you are solving, are there any other benefits to this change?_

# Feature Design

_TODO - a technical explanation of what you are changing to achieve this new functionality, it should be possible to write the code using the information in this section._

# Development Tasks

_TODO - a breakdown of the development process in stages, e.g. how will you go about implementing and gaining acceptance for this new functionality._

# Functional Testing and Verification

_TODO - we need to be able to test/verify new functionality, document it in this section._

# Example Usage

_TODO - we need to provide examples on how to use this new functionality._

# Example Audit Records

_TODO - if the new functionality includes new, or modified, audit records you should provide examples._

# Bugzilla and Issue Trackers

_TODO - links to the related GitHub issue and any other external trackers._
