# Prerequisites

- Sonatype account
- gpg credentials to sign artifacts

# Build and publish

```
export SONATYPE_USERNAME=...
export SONATYPE_PASSWORD=...
cd lib
bin/activator release
```

# Validate new version on Sonatype

https://oss.sonatype.org/#welcome

- staging repositories
- select aisnips repository
- click close + add message
- click release + add message