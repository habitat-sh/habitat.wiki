1) Blog post writer writes blog post (see [the www readme for details on format, etc](https://github.com/habitat-sh/habitat/blob/master/www/README.md))
2) Blog post writer submits a pull request with the new blog post
3) If the blog post writer is a member of the core team, they should immediately comment @acceptance approve in the PR to deploy the post to acceptance
4) If the blog post writer is not a member of the core team, they should request a core team member deploy it to acceptance
5) The blog post writer should post a link to the post on acceptance in the PR
6) At least one member of the core team should review the post. When the post passes review, the reviewer should immediately comment on the blog post @sentinels approve - this will deploy the post to production.

NOTE: If the blog post writer is a member of the core team and no one is available to review the post in a reasonable time frame, the writer may run @sentinels approve after reviewing their work on acceptance.