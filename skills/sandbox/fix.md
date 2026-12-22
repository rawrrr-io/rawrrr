## Step 2: fix it

You may change the code now.

1. Write the smallest change that removes the cause. No clean-ups, renames or reformatting along the way.
2. Add or change a test that fails without your change and passes with it, where the project has tests for this part.
   For a pure text or style change no test is needed.
3. Don't run the project's checks, build or whole test set: they all run by themselves right after you, in a fresh sandbox, and
   a person is waiting. After a pure text or style change run nothing. After a change of logic run only the one test file for it.
4. Look at `git status`: nothing may be left over from your work. Untracked `.bashrc`, `.profile`, `.gitconfig`,
   `.mcp.json`, `.idea`, `.vscode`, `scripts` and the like that you didn't make are placeholders of your tools: ignore
   them and don't mention them.
5. For a layout change, look for what else stands in the place you move something to, in every stylesheet.

If it turns out to need something you may not do, or far more than the plan said, stop and say so in `blocked`.

Answer with this JSON object and nothing else:

{"summary":"one sentence for the person who approves: what was wrong and what is different now","notes":["something the approver must know to decide, if any, in one plain sentence"],"page":"/path/in/the/app/where/the/change/shows or null","blocked":null}
