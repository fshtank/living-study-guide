**What a Jupyter Kernel Restart Accomplishes**

In Jupyter Notebooks, the **kernel** is a separate background Python process that actually executes your code, manages memory, imports modules, and holds your variables. The notebook interface (browser or IDE) is simply a client that communicates with this kernel process.

When you **restart the kernel**, you terminate that Python process and start a brand-new, clean Python interpreter. Specifically, restarting the kernel accomplishes the following:

---

**1. Re-scans and Discovers Newly Installed Packages and Entry Points**

* When you install packages or models from within the notebook (e.g. running `!pip install ...`, `%pip install ...`, or using `subprocess.run(['python', '-m', 'spacy', 'download', ...])` as in Cell #5), those packages are added to the virtual environment on disk by an external process.
* Running Python processes cache package metadata and module lookups (`importlib.metadata`, `sys.path`, `catalogue`, and `entry_points`). A running Python process often will not detect newly registered plugins or third-party entry points (such as spaCy’s `curated_transformer` factory in `spacy_factories`).
* **On restart**: The new Python process initializes from scratch, scanning the virtual environment’s package metadata and entry points. This is why restarting the kernel allowed spaCy to discover `curated_transformer` without needing manual imports.

---

**2. Completely Clears In-Memory State and Variables**

* Every variable, function, class, and DataFrame defined in executed cells (e.g. `language`, `total_words`, `spacy_models`, `nlp`) lives in the kernel's global memory (`globals()`).
* In Jupyter, cells can be executed out of order, edited, or re-run multiple times, often leaving behind "ghost" variables or altered state that can mask bugs.
* **On restart**: All in-memory objects are erased. Memory (RAM and GPU VRAM) held by large objects (such as PyTorch transformer weights or multi-gigabyte pandas DataFrames) is freed back to the operating system.

---

**3. Resets All Imported Modules (`sys.modules`)**

* In Python, running `import module` loads the code once and caches it in `sys.modules`. If you edit an imported file or change import statements in an existing session, re-running the cell usually will not reload the underlying module code.
* If a module or dependency was previously in a broken, half-imported, or conflicting state, running another cell in the same session can perpetuate import errors.
* **On restart**: `sys.modules` is wiped clean. Every `import` statement in your notebook will load the module freshly from disk.

---

**4. Ensures True Reproducibility**

* Restarting the kernel and running the notebook from top to bottom (Cell #1 through the end) proves that the notebook’s code is self-contained and reproducible.
* It guarantees that succeeding cells do not rely on leftover variables or temporary fixes executed earlier in the session.

---

**Summary in the Context of Your Notebook**

In your notebook, Cell #5 installed `en_core_web_trf` (and its dependency `spacy-curated-transformers`) via a subprocess. Because the kernel was already running, spaCy's component registry did not know about `'curated_transformer'`. 

Restarting the kernel killed the old Python process and spawned a fresh one that automatically read the newly installed entry points from `.venv`, allowing `spacy.load("en_core_web_trf")` in Cell #10 to work seamlessly.