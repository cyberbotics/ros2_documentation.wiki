This is a fork of the [official ROS 2 documentation repository](https://github.com/ros2/ros2_documentation).

When submitting a modification, the following steps must be followed:
1. Create a new branch from the [forked rolling branch](https://github.com/cyberbotics/ros2_documentation/tree/rolling) named according to your changes: `your-changes`.
2. Apply your changes to `your-changes`.
3. Create a Pull Request on this forked repository from `your-changes` to `rolling` for internal review.
4. Once the PR is approved, rebase the PR from `cyberbotics/ros2_documentation:rolling` to `ros2/ros2_documentation:rolling`. 
It is important to never create a PR from `cyberbotics:rolling` to `ros2_documentation:rolling`, as it would [accumulate commits over time](https://stackoverflow.com/questions/14680711/how-to-do-a-github-pull-request/14681796#14681796). 
  This is why the forked rolling branch is read-only and nothing can be pushed or merged into it.
5. Once the PR is approved by the `ros2` organization, the rolling branch of the fork (`cyberbotics:rolling`) can be synchronized with upstream.
There is a button `Sync fork` on the following page for this: https://github.com/cyberbotics/ros2_documentation/tree/rolling.
