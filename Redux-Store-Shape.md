```js
session: {
     user: {user data}
}
projects : {
     projects: {projectId : {project data}}
     singleProject: {singleProject data}
}
user: {
    currentUser: {
            backings: # of backings;
            saves: [{saved project data}...]
            other user data
    }
    backings: {
            projectId: {project data}
    }
    projects: {
            projectId: {project data}
    }
}
rewards: {
   rewards: {
         rewardId: {reward data}
   }
}

```