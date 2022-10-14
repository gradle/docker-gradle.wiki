# Troubleshooting: "ERROR: JAVA_HOME is set to an invalid directory: /opt/java/openjdk"

## What happened?

https://github.com/adoptium/containers/commit/df60032f19531a9c7effc22c3c994f9428277700 changed the default tags of eclipse-temurin (the base image for these images) from Ubuntu Focal (20.04) to Ubuntu Jammy (22.04). Since at the time, this project was not using tags in the `FROM` statements that pinned them to Focal, on 22-05-26, [this PR](https://github.com/docker-library/official-images/pull/12516) [triggered](https://github.com/docker-library/repo-info/commit/06ec1ab3ea5b085a93537ee64ea1b09b7b3bba85) new images to be published based on Jammy, without any changes in this project. This is because the build system that is managed by the Docker Library team automatically rebuilds downstream images so that things like vulnerability patches can be automatically applied. The fact this project did not pin to a specific OS isn't a best practice, but the impact of this wasn't fully appreciated until after the breakage. One of the most significant problems discovered with this upgrade was https://github.com/adoptium/containers/issues/215. @roumigus did some excellent research [here](https://github.com/adoptium/containers/issues/215#issuecomment-1142046045), which will be restated and expanded upon here, for posterity.

glibc 2.34 and newer contain https://sourceware.org/git/?p=glibc.git;a=commit;h=d8ea0d0168b190bdf138a20358293c939509367f, which defaults to using clone3. Ubuntu Jammy ships with 2.25, and thus contains this change in behavior. This meant that glibc expected the clone3 system call to be available, which was not in Docker until [this](https://github.com/moby/moby/commit/9f6b562dd12ef7b1f9e2f8e6f2ab6477790a6594) change in Docker (fix for [42680](https://github.com/moby/moby/issues/42680)).

## What fixes have been done to this project?

We now have `focal` and `jammy` tags on all applicable image variants. We did not roll back the default tags to Focal. So these are currently Jammy and will always be whatever the latest LTS Ubuntu version that is available from the Eclipse Temurin images going forward. If you want to pin to a specific version of Ubuntu, use one of those new tags.

## How can I verify which version of Ubuntu my image is using?

Run `docker run --rm gradle:[the-tag] cat /etc/lsb-release`. It will tell you the version of Ubuntu on your local image.

## What's the fix?

Upgrade your host Docker to [20.10.10](https://github.com/moby/moby/releases/tag/v20.10.10) or newer or switch to the `focal` image variants.

Alternatively, if neither of those is an option for some reason, you may be able to invoke Docker with an argument like `docker run --security-opt seccomp=allow_clone3.json` (see the ([docs](https://docs.docker.com/engine/security/seccomp/)) for creating that JSON file.