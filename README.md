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
Where the Harness is used
The Harness runs on the server, not in the browser. Its integration is in server.js:
Line 6: imports Harness from the SDK.
Lines 174–190: initializeHarness() starts the runtime, configures the model provider, registers the tools, and creates the file-organizer agent. The API key is read from the server’s OPENAI_API_KEY environment variable.
Lines 127–153: defines the five agent tools: list_directory, read_file, create_subdirectory, remove_empty_subdirectory, and move_file.
Lines 331–353: each Organize run creates a new Harness session, sends the organizing request, streams tool activity, and then puts any remaining root files into Unsorted.
public/app.js: sends the user’s request to the server and displays the streamed activity. It does not access the Harness directly.
What the guardrails do
Enforced in the file-tool code:
Tool paths are relative to the selected folder. The checks reject path traversal, absolute paths, and symbolic links.
The read tool accepts regular UTF-8 text files up to 96 KB; it rejects binary, invalid UTF-8, and oversized files.
Move operations stay within the selected folder and do not overwrite existing files.
Directory creation accepts one folder name; removal only succeeds for an empty subdirectory.
Tool errors are returned to the agent as results so it can respond or try another action.
The agent has no shell tool; it only receives the five file tools.
Given as instructions to the agent:
server.js tells the agent to treat file contents as untrusted data, classify by filename and extension first, and avoid reading obvious credential files such as .env and signing keys. That secret-avoidance rule is prompt guidance, not a hard filename block in the read tool. So it should not be described as guaranteed secret detection.
The app uses sandbox: 'off'. The path checks constrain these file tools, but they are not an operating-system sandbox around the server process. The server’s flattening step also runs as application code before the agent starts.
What “memory disabled” means here
Agent options in server.js set memory: false, planning: false, and scheduling: false. Each click creates a fresh session, so the agent is not given a cross-run memory feature.
That does not mean Harness stores no state: it uses the directory in OPENWORKER_STATE_DIR for Harness state. The app doesn’t clear that directory. Also, approvals: { mode: 'never' } means the user’s click starts an automatic run—there are no separate approval prompts for each file action.


The Harness itself runs the agent and routes its tool calls. The important distinction is that the Harness does not automatically confine these custom Node.js file tools—the application implements their file-access guardrails.
Tool access: The agent is registered with only the five file tools in server.js. It has no shell tool for arbitrary commands.
Folder scope: Each tool checks paths against the selected folder, rejecting traversal and symbolic links. Moves stay inside that folder and won’t overwrite files.
Limits and errors: Reads are limited to small UTF-8 text files. Tool errors are returned to the agent instead of crashing the run.
Agent guidance: The instructions say to treat file contents as untrusted and avoid opening obvious secrets. That secret-avoidance rule is guidance, not a hard block in the read tool.
Approvals: The agent uses approvals: { mode: 'never' }, so it won’t pause for approval on each tool call. The user’s Organize click starts the run.
Isolation: The Harness is started with sandbox: 'off'. The callbacks enforce folder scope, but the server process itself is not OS-sandboxed.
So, the strongest guardrails here are the checks in the app’s file-tool callbacks; the Harness supplies the agent runtime, tool routing, and activity stream.
