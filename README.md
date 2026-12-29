# Plus 9k

> [!NOTE]
> **Archived.** This early Ruby prototype replied to standalone `+1` comments.
> It is unmaintained and **not intended for use**. The workflow below is
> preserved for historical reference. For a maintained example of a Docker
> Action written in Rust, see [Plus9k Rust](https://github.com/dennissivia/plus9k.rs).

## Original documentation

### What it does

This action automatcially replies to `+1` comments to let the user know that a more helpful way is to either react with an emoji to an existing post or to provide more context.

### How it looks like

![Example comment](/docs/img/example-comment.png "Plus9k in action")

### Usage

Production example:

```yaml
on: [issue_comment]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Run plus-9k
      uses: scepticulous/action-plus-9k@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      with:
        MESSAGE: "Please do not use +1 comments :slightly_frowning_face:"
```

### Input

* The `GITHUB_TOKEN`-env-var is required
* `MESSAGE`-input is optional, the default is provided [here](/data/default-message.txt).

### License

The scripts and documentation in this project are released under the [GPLv3](LICENSE)
