---
title: numbered pagination
date: 2026-12-06
draft: false
---
I recently added numbered pagination to my Hugo-based website, [uly.me](http://uly.me), which uses the PaperMod theme. By default, PaperMod displays simple Previous and Next links at the bottom of a post listing. That works, but when you have a large archive of posts, numbered pagination makes navigation much easier. I wanted something more familiar, like `‹ 1 2 3 … 119 ›`, where visitors can jump directly to another page instead of clicking through one page at a time.

The process involved creating a local override of PaperMod's list template and building a custom pagination partial. The important thing is to avoid modifying the theme itself. PaperMod is installed as a Git submodule in my project under `themes/PaperMod`. Editing files directly inside that directory can create Git submodule changes that are separate from the main website repository. Instead, I created a project-level override.

## 1. Configure Hugo pagination

First, open `hugo.toml` in the root of your website and add the pagination configuration:

```
[pagination]
  pagerSize = 10
```

This tells Hugo to display 10 posts per page. You can adjust that number depending on how many posts you want displayed. Be sure to use an equals sign (`=`), not a colon (`:`), because TOML uses equals signs for configuration values.

## 2. Create a local override of PaperMod's list template

Next, copy PaperMod's existing list template into your project's own layouts directory:

```
cp themes/PaperMod/layouts/list.html layouts/list.html
```

This creates `layouts/list.html` in your main project. Hugo gives project-level layouts precedence over theme layouts, so this allows you to customize the listing page without changing PaperMod itself.

Because the theme is a Git submodule, I also restored its working directory after copying the file:

```
git -C themes/PaperMod restore .
```

This keeps the theme clean and ensures that the customization lives in the main website repository.

## 3. Replace the default pagination block

Open the newly created `layouts/list.html` and locate the original PaperMod pagination section near the bottom. Remove the existing Previous and Next pagination block. Replace it with this single line:

```
{{- partial "pagination.html" $paginator }}
```

The `$paginator` variable is already created earlier in PaperMod's list template. Passing it to the partial allows the custom pagination code to use Hugo's paginator information.

Make sure you remove the entire original pagination block. Otherwise, you will end up with both the original Previous/Next links and your new numbered navigation.

## 4. Create the custom pagination partial

Create a new file at:

```
layouts/partials/pagination.html
```

This partial generates the numbered navigation, including the previous and next arrows, page numbers, and ellipses when there are many pages.

The first few lines are important:

```
{{- $paginator := . -}}
{{- $current := $paginator.PageNumber -}}
{{- $total := $paginator.TotalPages -}}
```

Since the list template passes the paginator directly, the partial must use `.` as the paginator. It should not try to access `.Paginator` again.

The rest of the partial uses Hugo's paginator methods, including `Prev`, `Next`, `Pagers`, `PageNumber`, and `TotalPages`, to determine which links to display. The result is a compact navigation bar that shows nearby page numbers and uses ellipses to avoid displaying every page number at once.

## 5. Add styling and publish

I keep custom CSS in the project's `assets/css/extended/` directory, rather than editing PaperMod's stylesheet. My custom stylesheet is:

```
assets/css/extended/blank.css
```

This is where you can style the pagination links, active page, hover effects, spacing, and arrow controls to match your website.

Since my website is built and published through GitHub Actions, I committed the changes and pushed them to GitHub:

```
git add hugo.toml layouts/list.html layouts/partials/pagination.html assets/css/extended/blank.css
git commit -m "Add numbered pagination"
git push
```

GitHub Actions then builds the Hugo website and publishes the updated pages. During the process, I ran into a few template errors, including an incorrect paginator reference and missing variable declarations. I also had to remove the original PaperMod pagination block to prevent duplicate navigation. Once those issues were corrected, the numbered pagination worked as expected.

## Final thoughts

Adding numbered pagination to Hugo with PaperMod requires only a few files, but the important part is understanding how Hugo handles theme overrides and paginator objects. By keeping the changes in the main project instead of modifying the theme submodule, the customization remains intact when PaperMod is updated.

You can see the finished implementation on [uly.me](http://uly.me). It's a small improvement, but when a website has more than a thousand posts, having numbered page navigation makes browsing the archive considerably more convenient.