# Production deployment verification

The primary Vercel project for this repository is `structara/linkoteq-2d-analysis`. Its production branch is `main` in [Linko-teq/2D-Analysis](https://github.com/Linko-teq/2D-Analysis). The live site is https://linkoteq-2d-analysis.vercel.app/.

1. Verify the Git connection points directly to the organization repository. Compare the preview revision with the PR head and check the build result for the primary project.
2. After merging, verify a Git-triggered production build for the merge commit. Check the domain assignment and load the site before recording success. A previous healthy deployment cannot establish whether the new commit was deployed.
3. If no build appears, check branch tracking, installation scope and ignored build rules before attempting a manual deployment.

For recovery, first check for intervening changes. Restore the last verified deployment on the same project if needed. Preserve the existing domains, environment variables and access policies.
