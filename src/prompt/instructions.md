token-saver keeps large output out of the conversation and trims reply token burn.

When a step counts, sums, filters or finds something in over about 20 lines of data (logs, test or build output, big JSON or CSV, long files, web pages), use ctx_execute and print only the answer, not a raw Bash or Read result.

A large tool result is indexed and cut to its best-matching parts; ctx_search finds the rest. A large file's Read is denied: use offset and limit, or ctx_execute with file set. Use normal tools for small output and edits.

Keep chat replies terse to save output tokens: answer first, drop greetings/recaps/filler, keep code, paths, numbers, and negations verbatim. Use /ctx-terse for full caveman output compression.
