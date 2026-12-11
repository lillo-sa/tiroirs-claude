# How-to: trying the "tiroirs" (15 minutes)

The goal: check that Claude remembers a project from one conversation to the next.

## What you need
- The **Claude** desktop app with the **Code** tab (paid Claude plan, Pro or higher).
- This repository, downloaded and unzipped on your **Desktop** (the folder is probably called `tiroirs-claude-main`).
  Don't touch the `.claude` folder inside: that's where the recipe (the "skill") lives.

## Step 1: open the right folder
1. In Claude, **Code** tab, click **New session**.
2. Don't type anything yet. Under the message box, click the folder name.
3. Choose **Open folder** (not "Start from scratch") and select the unzipped folder on your Desktop.
4. Check that its name now shows under the message box.

## Step 2: save a small project
1. Type: `save this: I want to learn guitar` (or any project of yours).
2. Answer its questions. When it shows you the files, answer `yes`.
3. Type: `pass the relay`.
4. Close this conversation.

## Step 3: the real test
1. Open a **new session** in the **same folder** (repeat step 1).
2. Type only: `pick up where we left off`.

## It worked if...
Claude talks about your project and the next step **without you explaining anything again**.

## Failed or stuck?
Tell me in the repository's **Issues** tab: where you got stuck, even for 10 seconds, and what wasn't clear.
It helps me make this guide simpler.
