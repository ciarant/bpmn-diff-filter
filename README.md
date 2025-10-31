# BPMN Diff Filter

[Camunda Modeler](https://github.com/camunda/camunda-modeler) (and most BPMN 2.0 editors) store
both the process logic and the diagram layout in the same XML file. As a result, even small visual
edits - like moving a task or adjusting a connector - can produce large, noisy diffs that obscure
real logical changes.

This makes it difficult to review changes to BPMN files in version control when using Git's `diff` command
to show changes in the working tree or between commits.

Conveniently, Git provides a way to define custom diff drivers, which specify how Git computes differences
for particular file types.

`bpmn-diff-filter` is such a filter for BPMN files. It filters out non-semantic (layout-only) differences
so that only the changes affecting actual process logic appear in diffs. The result is a much clearer view
of what really changed, ignoring updates to coordinates, bounds, labels, and other diagram interchange (DI) metadata.

## Setup

**Requirements:**
- Python 3.6+

For team projects, it’s usually best to keep the filter script inside the repository, so that everyone shares the
same configuration. A common convention is to place it under `scripts/bpmn-diff-filter.py`.

Make sure the script is executable:
```bash
chmod +x scripts/bpmn-diff-filter.py
```

Next, tell Git to use the filter for `.bpmn` files by defining a custom diff driver.

1. Register the diff driver in your Git configuration (repository-local or globally)
```bash
# For the current repository
git config diff.bpmn.textconv "python3 scripts/bpmn-diff-filter.py"

# Or globally, for all repositories
git config --global diff.bpmn.textconv "python3 /path/to/bpmn-diff-filter.py"
```

> **Note:** This setting is stored locally and is not shared via Git.
Each developer who clones the repository will need to run this command once on their machine.

2. Create a `.gitattributes` file in the root directory of your project
```bash
# Use custom diff filter for BPMN files to improve readability
*.bpmn diff=bpmn
```

Commit this file so that everyone in the team shares the same configuration.
```bash
git add .gitattributes
git commit -m "Add BPMN diff configuration"
```

## Usage
Once configured, hyou can use `git diff` and `git show` as usual. Git will automatically invoke `bpmn-diff-filter`
to filter out layout-only changes when it compares `.bpmn` files.

For example:
```bash
git diff
```

Without the filter, even a small layout tweak (like moving a task slightly) can produce a large diff full
of coordinate and bounds changes.

```diff
- <bpmndi:BPMNShape id="Activity_1_di" bpmnElement="Activity_1">
-   <dc:Bounds x="201" y="95" width="100" height="80"/>
- </bpmndi:BPMNShape>
+ <bpmndi:BPMNShape id="Activity_1_di" bpmnElement="Activity_1">
+   <dc:Bounds x="220" y="95" width="100" height="80"/>
+ </bpmndi:BPMNShape>
```

With the filter enabled, those layout-only differences are ignored and only semantic changes to the
process logic are shown.

```diff
- <bpmn:sequenceFlow id="Flow_1" sourceRef="Task_A" targetRef="Task_B"/>
+ <bpmn:sequenceFlow id="Flow_1" sourceRef="Task_A" targetRef="Task_C"/>
```

This makes reviews far easier to read and keeps your Git history focused on meaningful workflow changes.

> **Tip:** The filter also works automatically in your preferred Git client or IDE since they all rely on Git’s
built-in diff mechanism under the hood.

## How it works
Git’s `textconv` feature allows a diff driver to run a command that converts files into plain text before
comparing them. `bpmn-diff-filter` uses this mechanism to preprocess `.bpmn` files so that only the
logical structure of the process is compared, not its visual layout.

When Git runs a diff:
1. It calls bpmn-diff-filter for each version of the BPMN file.
2. The script parses the XML and removes all Diagram Interchange (DI) elements and attributes related to
layout - such as coordinates, bounds, labels, and waypoints.
3. It then outputs the remaining XML in a consistent, predictable format so that two logically identical
workflows produce the same text.
4. Git performs a normal line-based diff on that simplified output.

Because the filter only transforms the file contents temporarily during diff operations, it never modifies or
overwrites your actual `.bpmn` files.