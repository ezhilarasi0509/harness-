# harness-
I built Gather, a local file-organizing web app powered by the OpenWorker Harness SDK.
When someone chooses a folder and clicks Organize, the app first flattens its regular files into the folder’s root and removes the now-empty original directories. Then an OpenWorker agent examines the files and uses custom tools to list directories, read text files, create subfolders, remove empty folders, and move files. The UI streams the agent’s tool calls so you can follow its work.
A few implementation details:
The Node.js server starts the managed OpenWorker Harness runtime, configures the model, registers the tools, and creates the agent.
Each organize run gets a fresh session. Agent memory, planning, and scheduling are disabled, so the agent doesn’t carry a memory between runs. Harness runtime state is stored separately in the configured state directory.
The agent has file tools rather than a shell tool. The callbacks confine paths to the selected folder, reject path traversal and symbolic links, and never overwrite an existing destination file.
The read tool accepts small UTF-8 text files and rejects binary, invalid, or oversized files. The agent is instructed to classify by filename and file type first, and avoid opening obvious credential files.
If the agent leaves regular files at the root, the app moves them into an Unsorted subfolder.
In my test run, Gather organized 31 files into six category folders.
The app runs locally, but small relevant text may be sent to the configured model for categorization. The credential-avoidance rule is agent guidance, not guaranteed secret detection—so I’d use a sanitized demo folder for screenshots or public demos.
#OpenWorker #AI #DeveloperTools #Automation #BuildInPublic
