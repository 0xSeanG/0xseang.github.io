---
name: verify
description: Prove a change to the Bacon, Butter, and Red Wine recipe site works end to end before opening or updating a pull request. Checks the diff scope, recipe front matter and category pages, images, links, secrets and personal info, and a Jekyll build (or the GitHub Pages build on the commit), and reports pass or fail for each step.
---

# Verify a recipe-site change

Run this from the repo root after making a change and before opening or pushing to a pull request. This repo is a Jekyll site published at baconbutterredwine.com. Recipes live under `_recipes/<category>/`. There is no `SUMMARY.md`. Verification is the checks below. Use the existing `Gemfile` for the Jekyll build. Don't add gems or other tooling to the repo to run these checks.

Report each step as PASS, FAIL or SKIPPED (with the reason). If any step fails, fix it or explain it in the PR. Don't open the PR without reporting a failure.

## 1. Check what changed

```bash
git fetch origin master
git status --short
git diff --stat origin/master...HEAD
git diff origin/master...HEAD
```

- PASS if every changed file is one the task asked for.
- FAIL if the diff touches anything else, deletes a recipe, or adds a binary, script, workflow or dependency file that Sean didn't ask for.
- Read the full diff, not just the file list. Look for stray pasted text from other apps, like the "Project content / Recipes in markdown" block that was once left at the end of beef and broccoli.

## 2. Check the recipe format

The repo is not fully consistent in the recipe body, so compare each changed recipe with how it looked before and with its neighbors. Don't reformat a recipe just to match the list below.

Every recipe file **must** have YAML front matter like this:

```yaml
---
layout: recipe
title: "Recipe Title"
category: main
category_label: "Main Dishes"
---
```

- `layout` is `recipe`.
- `title` is the recipe name.
- `category` matches the folder under `_recipes/` (`appetizers`, `bread`, `breakfast`, `dessert`, `main`, `sandwiches`, `sides`, `soups`).
- `category_label` matches the `title` of `_pages/<category>.md`.
- `_pages/<category>.md` exists, uses `layout: category`, and its `category` matches the folder.
- The filename is kebab-case, and the file sits in the right category folder.
- The site has no `SUMMARY.md`. Do not add one. Listing comes from the collection, the category pages, and `index.html`.

For a **new** recipe, the usual body format is:

- A `Source:` line near the top: a URL, a site name, or `Family recipe (...)`. Some existing recipes have no `Source:` line, so a missing one on an existing recipe is not a failure. `**Source:**` also appears on Chicken Crescent Wreath; leave that as it is unless the task asks.
- `### Ingredients` and `### Directions`, in that order, with `*` bullets for ingredients and numbered steps. A few older recipes (Olive Dip, Smoked Buffalo Chicken Bombs, Popovers, Traeger Chocolate Chip Cookies) use plain `Ingredients`/`Directions`/`Instructions`/`Steps` lines, or skip those headings. Leave those as they are unless the task asks.
- The recipe title lives in the front matter. Do not add a `#` heading unless the task asks.

For **every** changed recipe:

- Sean's notes or changes are kept and labeled as his, or as the family member's who gave them.
- Every quantity, unit, temperature and time matches the source. If you aren't sure, don't guess. Ask.

Front matter, folder, and category-page check (run on every recipe, not only the diff):

```bash
python3 - <<'EOF'
import os, re, glob, sys

def parse_fm(path):
    text = open(path, encoding="utf-8").read()
    if not text.startswith("---"):
        return None, text
    parts = text.split("---", 2)
    if len(parts) < 3:
        return None, text
    fm = {}
    for line in parts[1].splitlines():
        if ":" not in line:
            continue
        k, v = line.split(":", 1)
        fm[k.strip()] = v.strip().strip('"').strip("'")
    return fm, parts[2]

pages = {}
page_fails = []
for path in sorted(glob.glob("_pages/*.md")):
    fm, _ = parse_fm(path)
    if not fm or fm.get("layout") != "category":
        continue
    cat = fm.get("category")
    if not cat:
        page_fails.append(f"{path}: category page missing category")
        continue
    pages[cat] = {"path": path, "title": fm.get("title", "")}
    expected = f"_pages/{cat}.md"
    if path != expected:
        page_fails.append(f"{path}: expected {expected}")

fails = list(page_fails)
folders = sorted(
    d for d in os.listdir("_recipes") if os.path.isdir(os.path.join("_recipes", d))
)
for folder in folders:
    if folder not in pages:
        fails.append(f"_recipes/{folder}/ has no _pages/{folder}.md")

for path in sorted(glob.glob("_recipes/*/*.md")):
    folder = path.split("/")[1]
    name = os.path.basename(path)
    fm, body = parse_fm(path)
    if fm is None:
        fails.append(f"{path}: missing YAML front matter")
        continue
    for key in ("layout", "title", "category", "category_label"):
        if not fm.get(key):
            fails.append(f"{path}: missing {key}")
    if fm.get("layout") != "recipe":
        fails.append(f"{path}: layout is {fm.get('layout')!r}, expected 'recipe'")
    if fm.get("category") != folder:
        fails.append(f"{path}: category {fm.get('category')!r} != folder {folder!r}")
    if folder not in pages:
        fails.append(f"{path}: no matching _pages/{folder}.md")
    elif fm.get("category_label") != pages[folder]["title"]:
        fails.append(
            f"{path}: category_label {fm.get('category_label')!r} != page title {pages[folder]['title']!r}"
        )
    if not re.fullmatch(r"[a-z0-9]+(?:-[a-z0-9]+)*\.md", name):
        fails.append(f"{path}: filename is not kebab-case")

if os.path.exists("SUMMARY.md"):
    fails.append("SUMMARY.md is present; this Jekyll site does not use it")

print("category pages:", ", ".join(f"{c} -> {pages[c]['path']}" for c in sorted(pages)) or "none")
print("recipe files:", len(glob.glob("_recipes/*/*.md")))
if fails:
    print("FAIL")
    for f in fails:
        print(" -", f)
    sys.exit(1)
print("PASS: front matter, folders, and category pages match")
EOF
```

Quick scan of changed Markdown:

```bash
for f in $(git diff --name-only origin/master...HEAD -- '*.md'); do
  [ -f "$f" ] || continue
  echo "== $f"
  awk 'BEGIN{c=0} /^---$/{c++; print; if(c==2) exit; next} c==1{print}' "$f"
  grep -nE '^(\*\*)?Source:(\*\*)?|^#{2,3} (Ingredients|Directions|Instructions)' "$f"
done
```

- FAIL if any recipe is missing required front matter, if `category` does not match the folder, or if `_pages/<category>.md` is missing or disagrees with `category_label`.
- A docs-only change with no recipe files in the diff can still PASS this step after the repo-wide front matter check.

## 3. Check category pages and listings

There is no `SUMMARY.md`. Every recipe must show up through its category, and every category folder must have a listing page.

```bash
python3 - <<'EOF'
import os, re, glob, sys

fails = []
index = open("index.html", encoding="utf-8").read()
folders = sorted(
    d for d in os.listdir("_recipes") if os.path.isdir(os.path.join("_recipes", d))
)
for folder in folders:
    page = f"_pages/{folder}.md"
    if not os.path.exists(page):
        fails.append(f"missing {page}")
        continue
    text = open(page, encoding="utf-8").read()
    if f"category: {folder}" not in text:
        fails.append(f"{page}: category is not {folder}")
    if f"/{folder}/" not in index:
        fails.append(f"index.html does not link /{folder}/")
    recipes = glob.glob(f"_recipes/{folder}/*.md")
    if not recipes:
        fails.append(f"_recipes/{folder}/ is empty")

listed_pages = set()
for path in glob.glob("_pages/*.md"):
    text = open(path, encoding="utf-8").read()
    m = re.search(r"^category:\s*(\S+)", text, re.M)
    if m and "layout: category" in text:
        listed_pages.add(m.group(1).strip())
for cat in listed_pages:
    if cat not in folders:
        fails.append(f"_pages/{cat}.md has no _recipes/{cat}/ folder")

print("recipe folders:", ", ".join(folders))
print("category pages:", ", ".join(sorted(listed_pages)))
if fails:
    print("FAIL")
    for f in fails:
        print(" -", f)
    sys.exit(1)
print("PASS: every category folder has a page and a homepage link")
EOF
```

- FAIL on a missing category page, a category page with no folder, or a homepage that does not link a category that has recipes.
- A new category needs `_recipes/<category>/`, `_pages/<category>.md`, and a homepage card. Don't add those unless the task asks.

## 4. Check images and links

```bash
# Local images and links must exist
grep -rnoE 'src="[^"]+"|\]\([^)]+\)' --include=*.md --include=*.html . | grep -vE 'https?://|\]\(javascript:|\{\{'
```

- Open each local path from the file it appears in. Site images live under `images/` (for example `images/cookbook-cover.png` and `images/avatar.svg`). Layouts often point at them with Liquid such as `{{ site.baseurl }}/images/cookbook-cover.png`. Skip `_site/` if a local build left it behind.
- The local-link grep can match the regex in this skill file. Ignore that hit.
- Existing recipe photos on Smoked Buffalo Chicken Bombs and Traeger Chocolate Chip Cookies are remote WordPress URLs. Leave them unless the task asks.
- For each `https://` link added or changed in this PR, fetch it and note the status:

```bash
python3 - <<'PY'
import re, subprocess
diff = subprocess.check_output(["git", "diff", "origin/master...HEAD"], text=True)
urls = set()
for line in diff.splitlines():
    if line.startswith("+") and not line.startswith("+++"):
        urls.update(re.findall(r"https?://[^\s)\]>'\"`]+", line))
for u in sorted(urls):
    u = u.rstrip(".,;:")
    code = subprocess.check_output(
        ["curl", "-s", "-o", "/dev/null", "-L", "-m", "20", "-A", "Mozilla/5.0", "-w", "%{http_code}", u],
        text=True,
    )
    print(f"{code}  {u}")
PY
```

- 200 is a pass. Many recipe sites refuse automated requests: 402, 403, 406 and 429 usually mean that, not a broken link. Mark those SKIPPED and say so.
- A 404 or a DNS failure is a WARN. Open the link in a browser if you can, or report it to Sean. Don't replace or remove a source link on your own.
- Links that were already in the repo and that this PR didn't touch are not this PR's problem. List any that fail, but don't fix them unless asked.
- FAIL on any `javascript:` or `data:` link, or a URL shortener.

## 5. Security checks (from docs/SECURITY.md)

**Secrets**, in the working tree and in the commits on this branch:

```bash
git grep -nIE 'gh[pousr]_[A-Za-z0-9]{20,}|github_pat_|AKIA[0-9A-Z]{16}|xox[baprs]-|sk-[A-Za-z0-9]{20,}|BEGIN [A-Z ]*PRIVATE KEY|password\s*[:=]|api[_-]?key\s*[:=]' -- . || echo "no secrets in tree"
git log -p origin/master..HEAD | grep -nE 'gh[pousr]_[A-Za-z0-9]{20,}|github_pat_|AKIA[0-9A-Z]{16}|xox[baprs]-|sk-[A-Za-z0-9]{20,}|BEGIN [A-Z ]*PRIVATE KEY' || echo "no secrets in branch commits"
```

If something matches, stop. Don't push. Tell Sean.

The secret patterns live in this skill file, so `git grep` and `git log -p` will match those lines. That is not a leak. Read every hit. A real token, key, or password is a FAIL.

**Personal info**, in added lines only:

```bash
git diff origin/master...HEAD | grep '^+' | grep -nE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}|\(?[0-9]{3}\)?[-. ][0-9]{3}[-. ][0-9]{4}|[0-9]+ [A-Z][a-z]+ (Street|St|Road|Rd|Avenue|Ave|Lane|Ln|Drive|Dr)\b' || echo "no email, phone or street address added"
```

Also read the added lines for new names of people, especially children. Existing nicknames (Mamma G, Gramp, LuLu) are fine.

**Injected content**, in added lines only:

```bash
git diff origin/master...HEAD | grep '^+' | grep -niE '<script|<iframe|javascript:|on[a-z]+\s*=|<style|ignore (all |previous )?instructions' || echo "no scripts or embedded instructions added"
```

This skill and `docs/SECURITY.md` mention those strings as things to look for. Hits in those two files are expected. A hit in a recipe, page, layout, or include is a FAIL.

**Photos**: for any added image file, check for location data:

```bash
for f in $(git diff --name-only --diff-filter=A origin/master...HEAD | grep -iE '\.(png|jpe?g|heic|webp)$'); do
  python3 -c "import sys;d=open(sys.argv[1],'rb').read();print(sys.argv[1],'GPS/EXIF present' if (b'Exif' in d[:65536] or b'GPS' in d or b'eXIf' in d) else 'no EXIF/GPS found')" "$f"
done
```

**Process**: confirm the change is on a branch, not `master`, and that nothing was merged.

```bash
git branch --show-current
```

## 6. Preview (Jekyll build, or GitHub Pages)

Build the site locally:

```bash
bundle install
bundle exec jekyll build
```

- PASS if the build finishes with no error.
- After a recipe change, confirm the recipe HTML exists under `_site/recipes/<category>/` and that the category page lists it.
- `_site/` is gitignored. Don't commit it.
- `_config.yml` does not exclude `vendor/`. If Bundler installs gems into `vendor/bundle` inside the repo, Jekyll 3 will try to read those gem files and the build can fail. Install gems outside the source tree, for example `bundle config set --local path /tmp/jekyll-github-pages-bundle`, then build. Don't commit `vendor/`, `.bundle/`, or `Gemfile.lock`.
- `docs/SECURITY.md` is marked `published: false`. After the build, `_site/docs/` should be absent.
- If the local build cannot run, check the GitHub Pages build on the commit instead:

```bash
gh api repos/0xSeanG/0xseang.github.io/pages/builds/latest
gh api repos/0xSeanG/0xseang.github.io/commits/$(git rev-parse HEAD)/check-runs
```

GitHub Pages publishes `master`. A pull-request branch is not the live site until it is merged. For a PR, the local `bundle exec jekyll build` is the preview. After a merge, the Pages build result on that `master` commit is the live check.

`.ruby-version` says `2.4.3`. If the local Ruby is newer, still run `bundle exec jekyll build` and note the Ruby version in the report.

## 7. Report

Put this in the PR description or the handoff message:

```
Verify results
1. Diff scope:        PASS/FAIL
2. Recipe format:     PASS/FAIL
3. Category pages:    PASS/FAIL
4. Images and links:  PASS/FAIL/SKIPPED
5. Secrets:           PASS/FAIL
   Personal info:     PASS/FAIL
   Injected content:  PASS/FAIL
   Photos:            PASS/FAIL/SKIPPED
   On a branch:       PASS/FAIL
6. Preview:           PASS/FAIL/SKIPPED (Jekyll build or Pages result)
Open questions for Sean: ...
```
