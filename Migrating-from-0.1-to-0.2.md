I don't like breaking backwards compatibility, but to be able to add new features I felt I had to. This means that updating from 0.1 to 0.2 *might* require code changes. 

# Slimmer public API

Previously __init__.py included a lot of public methods. Some of these have been moved:

```diff
from conllu import parse
from conllu import parse_tree
```
These two work just like they did before. But they now return a `TokenList` or `TokenTree` instead of a raw list. See next heading on how to handle this.

```diff
-from conllu.parser import parse
-from conllu.parser import parse_tree
+from conllu import parse
+from conllu import parse_tree
```
Importing `parse` and `parse_tree` for `conllu.parser` is no longer supported. Remove ".parser" and the imports will work again.

```diff
-from conllu.parser import parse_with_comments
```
parse_with_comments is now removed. When using `parse` comments are automatically included. You can access them with by accessing the new `metadata` property on the returned TokenList.

```diff
-from conllu.parser import serialize_tree
-from conllu.tree_helpers import print_tree 
```
These two methods have been moved to `TokenTree` that is returned from `parse_tree`. `serialize_tree` is now `tree.serialize()`, and `print_tree` is now `tree.print_tree()`.

# Returning TokenLists and TokenTrees instead of lists

The return values from both parse and parse_tree have changed.

```python
sentences = parse(raw_conllu_str)
sentence = sentences[0]
for token in sentence:
    print(token)
```
This code will keep working since TokenList has a __getitem__ defined that makes it work like a list. If you relied on some other part the return value behaving like a list, you might have to change that.

```diff
sentences = parse_tree(raw_conllu_str)
root = sentences[0]
-print(root.data, root.children)
+print(root.token, root.children)
```
When switching from `TreeNode` to `TokenTree` I've also changed `data` to instead be `token`. So you have to change all places where you access `.data` to access `.token` instead.