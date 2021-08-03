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
