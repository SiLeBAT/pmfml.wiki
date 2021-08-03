# Builds
pmfml has different builds or jobs using GitHub actions that are found at `.github/workflows`:
- Regular build
- Test build
- Release build

## Regular build
This is a regular Maven build running on JDK 8 and triggered for every commit in every branch. Maven dependencies are cached. This build is defined by the job *build* in the action `.github/workflows/basic.yml`.

```YAML
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up JDK 1.8
        uses: actions/setup-java@v1
        with:
          java-version: 1.8
      - name: Cache local Maven repository
        uses: actions/cache@v2
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-maven-
      - name: Build with Maven
        run: mvn --batch-mode verify
```

## Test build
This build runs on JDK 11 and is triggered for every commit in every branch. At the end of the build a SonarCloud report with vulnerabilities and bugs is generated and uploaded to https://sonarcloud.io/dashboard?id=SiLeBAT_pmfml. Maven dependencies are cached. This build is defined by the job *test* in the action `.github/workflows/test.yml`.

### Why not reusing the regular build?
Because our KNIME stack is targeting JDK 8 and SonarCloud requires at least JDK 11 the build needs to be executed for JDK11. This is almost the same build as the regular build but could give new warnings like new features that are included in JDK11.

### SonarCloud configuration
The SonarCloud report is configured in the *pom.xml*.

```xml
<sonar.projectKey>SiLeBAT_pmfml</sonar.projectKey>
<sonar.organization>silebat</sonar.organization>
<sonar.host.url>https://sonarcloud.io</sonar.host.url>
```

### Tokens
Uploading the report needs authenticating into SonarCloud.io that is possible with the environment variables *GITHUB_TOKEN* and *SONAR_TOKEN*. *GITHUB_TOKEN* is generated automatically by GitHub when pushing a commit and *SONAR_TOKEN* is taken from the configuration of https://sonarcloud.io/dashboard?id=SiLeBAT_pmfml and stored as a secret in this repository.

```YAML
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - uses: actions/checkout@v2
      - name: Set up JDK
        uses: actions/setup-java@v1
        with:
          java-version: 11
      - name: Cache local Maven repository
        uses: actions/cache@v2
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-maven-
      - name: Build and analyze
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Needed to get PR information, if any
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
```

## Release build
This build runs on JDK 8 and is triggered when a new release is created on GitHub. Maven dependencies are cached. This build is defined by the job *publish* in the action `.github/workflows/deploy.yml`.

```YAML
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-java@v2
        with:
          distribution: 'adopt'
          java-version: '8'
      - name: Publish package
        run: mvn --batch-mode deploy
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

The release is published to the GitHub packages repository and is configured in the *pom.xml*.
```xml
<repository>
  <id>github</id>
  <name>GitHub Packages</name>
  <url>https://maven.pkg.github.com/silebat/pmfml</url>
</repository>
```

Packages are available at https://github.com/orgs/SiLeBAT/packages?repo_name=pmfml.
