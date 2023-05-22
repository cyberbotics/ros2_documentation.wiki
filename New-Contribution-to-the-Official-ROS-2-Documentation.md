This is a fork of the [official ROS 2 documentation repository](https://github.com/ros2/ros2_documentation).

When submitting a modification, the following steps must be followed:
1. Create a new branch from the [forked rolling branch](https://github.com/cyberbotics/ros2_documentation/tree/rolling) named according to your changes: `your-changes`.
2. Create another branch from `your-changes` named `your-changes-intern`.
3. Apply your changes to `your-changes-intern`.
4. Create a Pull Request on this forked repository from `your-changes-intern` to `your-changes` for internal review.
5. Once the PR is approved and merged, create a new PR from `cyberbotics:your-changes` to `ros2_documentation:rolling`. 
It is important to never create a PR from `cyberbotics:rolling` to `ros2_documentation:rolling`, as it would [accumulate commits over time](https://stackoverflow.com/questions/14680711/how-to-do-a-github-pull-request/14681796#14681796).
6. Once the PR is approved by the `ros2` organization, the rolling branch of the fork (`cyberbotics:rolling`) can be synchronized with upstream.
There is a button `Sync fork` on the following page for this: https://github.com/cyberbotics/ros2_documentation/tree/rolling.
