Set of traffic rules for managing how multiple people work together on a software project. It helps everyone know when and where they can "drive" their changes into the project without causing crashes (i.e., conflicts or issues).

## Branches

Think of a branch as a parallel universe for your project where you can develop features, fix bugs, or experiment with new ideas without affecting the main project's stability.

### 🏆 main
Where the final product lives, always in a ready-to-use state.

### 🚧 develop branch
Where all the work in progress gathers and gets tested together.

![image](https://github.com/SEA-AI/.github/assets/35779409/669edec1-d29b-4294-beb6-7997c3aeeb24)

### 🧪 feature/feature_name
Individual paths where each person works on their new features, away from the main traffic, until their work is ready to merge into the development lane.

<img src="https://github.com/SEA-AI/.github/assets/35779409/dd818b00-141a-45df-82df-b170a1ca5ffe" width="100%">

### 🚀 release/vX.X.X
Short stretches where final adjustments are made before merging into the main and development lanes.

![image](https://github.com/SEA-AI/.github/assets/35779409/6f1abf46-137c-4974-989c-c52524f48eef)

### 🌶️ hotfix/hotfix_name
Quick paths to fix any sudden problems on the main lane, which are then merged back to keep everything running smoothly.

![image](https://github.com/SEA-AI/.github/assets/35779409/da9eef60-4aca-402e-8127-7caf5dbd42eb)

## 📜 [Suggested] Roadmap for working on user story or task

- [ ] Before starting to code, find a partner to define tests for the given task
- [ ] Create a branch for the given task
- [ ] Create a Pull Request when code is ready to be reviewed
- [ ] Find someone to review your code
  - Tests must also be reviewed
- [ ] Discuss any proposed changes
- [ ] Document changes in wiki
- [ ] Merge Pull Request into `develop` branch


## Additional Resources:
- [Attlasian's Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=What%20is%20Gitflow%3F,by%20Vincent%20Driessen%20at%20nvie.)
- [Cool interactive tutorial](https://learngitbranching.js.org/)