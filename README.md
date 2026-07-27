##### build the project

    ./gradlew build

##### build Docker image called java-app. Execute from root

    docker build -t java-app .

##### push image to repo 

    docker tag java-app demo-app:java-1.0

-----

Notes:
- Requires JDK 17+ to build and run.
- The CI workflow pushes to Docker Hub using the `DOCKER_USERNAME` and `DOCKER_PASSWORD` repository secrets. Add them under Settings -> Secrets and variables -> Actions in your GitHub repo.
- The default branch is `master`. To use `main`, rename the branch on GitHub and update the `on:` triggers in `.github/workflows/ci.yml`.