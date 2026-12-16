# CCARF - 162 câu hỏi

## Câu 1 (ID t1q1) - _Chọn 1_

A developer asks the agent to investigate why a specific API endpoint intermittently returns 500 responses. The codebase has 200+ files and the developer doesn't know which components are involved. The agent must trace the error through routing, middleware, business logic, and database layers. What task decomposition approach would be most effective?

> Một lập trình viên yêu cầu agent điều tra lý do một API endpoint cụ thể thỉnh thoảng trả về lỗi 500. Codebase có hơn 200 file và lập trình viên không biết những thành phần nào liên quan. Agent phải lần theo lỗi qua các tầng routing, middleware, business logic và database. Cách tiếp cận phân rã tác vụ nào sẽ hiệu quả nhất?

- A. Run parallel worker agents on the file system of four layers, then combine their findings to reconstruct the complete error path.
- **B. Have the agent dynamically generate investigation subtasks based on what it discovers at each step, adapting its exploration plan as new information about the error path emerges.** ✅
- C. Define a fixed sequence of investigation steps upfront—grep for error handlers, then examine middleware, then check database queries, then examine middleware-woven code.
- D. Have the agent first create a comprehensive plan mapping all code paths through documented components before beginning any exploration or code reading.

**Đáp án đúng: B**

_Mẹo: Thấy đề điều tra/gỡ lỗi mà chưa biết thành phần nào liên quan → chọn kế hoạch thích ứng, sinh subtask động theo phát hiện; loại pipeline cố định hoặc chia sẵn theo layer._

## Câu 2 (ID t1q2) - _Chọn 1_

Your agent needs to insert a new helper function into the middle of a 150-line utility module, between two existing functions. The Edit tool fails because its old_string parameter cannot find unique text to match – the file has repetitive docstrings, variable names, and structural patterns. What's the most reliable way to complete this insertion?

> Agent của bạn cần chèn một hàm helper mới vào giữa một module tiện ích dài 150 dòng, nằm giữa hai hàm hiện có. Công cụ Edit thất bại vì tham số old_string không tìm được đoạn văn bản duy nhất để khớp – file có các docstring, tên biến và mẫu cấu trúc lặp đi lặp lại. Cách đáng tin cậy nhất để hoàn thành việc chèn này là gì?

- **A. Use Read to load the file, add the function at the appropriate location, then Write the updated file** ✅
- B. Use Edit's replace_all parameter to target a common pattern and embed the new function in the replacement text
- C. Use Edit with an extremely long old_string capturing 30+ lines of context to guarantee uniqueness
- D. Use Bash to append the function definition to the end of the file using heredoc syntax

**Đáp án đúng: A**

_Mẹo: Thấy tool Edit không match được old_string duy nhất vì file lặp nhiều → chọn Read toàn file rồi Write lại; loại cách cố ép Edit hoặc đổi sang tool khác ít tin cậy._

## Câu 3 (ID t1q3) - _Chọn 1_

An engineer used Claude Code yesterday to investigate authentication flows in a legacy monolith, building up significant context over a 2-hour session. Today she wants to continue that specific investigation. She's worked on three other codebases since then and knows the session was named "auth-deep-dive". How should she resume?

> Hôm qua một kỹ sư đã dùng Claude Code để điều tra các luồng xác thực trong một monolith cũ, tích lũy được lượng ngữ cảnh đáng kể qua phiên làm việc kéo dài 2 giờ. Hôm nay cô ấy muốn tiếp tục cuộc điều tra cụ thể đó. Kể từ đó cô đã làm việc trên ba codebase khác và biết phiên đó được đặt tên là "auth-deep-dive". Cô ấy nên tiếp tục phiên như thế nào?

- **A. Use --resume auth-deep-dive to load that specific session by name** ✅
- B. Use --session-id with the UUID from yesterday's session transcript file
- C. Use --continue to pick up where the most recent conversation left off
- D. Start fresh and re-read the same files

**Đáp án đúng: A**

_Mẹo: Thấy đề cần quay lại một session cụ thể đã có tên → dùng --resume kèm tên session; loại cách bắt đầu session mới rồi tự tóm tắt lại._

## Câu 4 (ID t1q4) - _Chọn 1_

An engineer's exploration subagent spent 30 minutes analyzing a legacy payment system, reading 47 files and documenting data flows. The session was interrupted when the engineer's connection dropped. While away, a teammate merged a PR that renamed two utility functions. The engineer wants to continue the same exploration. What's the most effective approach?

> Subagent khám phá của một kỹ sư đã dành 30 phút phân tích một hệ thống thanh toán cũ, đọc 47 file và ghi lại các luồng dữ liệu. Phiên bị gián đoạn khi kết nối của kỹ sư bị ngắt. Trong lúc vắng mặt, một đồng đội đã merge một PR đổi tên hai hàm tiện ích. Kỹ sư muốn tiếp tục cuộc khám phá đó. Cách tiếp cận hiệu quả nhất là gì?

- A. Resume the subagent from its previous transcript without mentioning the changes–the architecture understanding remains valid.
- **B. Resume the subagent from its previous transcript and inform it about the renamed functions.** ✅
- C. Launch a fresh subagent and include the prior transcript in the initial prompt for context.
- D. Launch a fresh subagent with a summary of prior findings.

**Đáp án đúng: B**

_Mẹo: Thấy session bị gián đoạn nhưng codebase chỉ đổi nhỏ → resume từ transcript cũ và báo cho agent biết thay đổi; loại bỏ hết làm lại từ đầu._

## Câu 5 (ID t1q5) - _Chọn 1_

Your agent has spent 25 minutes exploring a game engine's rendering subsystem–reading shader code, buffer management, and frame synchronization logic. An engineer now asks it to understand how the physics engine integrates with rendering for collision debug overlays. You notice recent responses reference "typical rendering patterns" rather than the specific VulkanPipeline and FrameGraph classes it discovered earlier. What's the most effective approach?

> Agent của bạn đã dành 25 phút khám phá hệ thống con rendering của một game engine – đọc code shader, quản lý buffer và logic đồng bộ khung hình. Hiện một kỹ sư yêu cầu nó tìm hiểu cách physics engine tích hợp với rendering cho các lớp phủ debug va chạm. Bạn nhận thấy các phản hồi gần đây nhắc đến "typical rendering patterns" thay vì các lớp VulkanPipeline và FrameGraph cụ thể mà nó đã khám phá trước đó. Cách tiếp cận hiệu quả nhất là gì?

- A. Use /clear to reset context completely, then start fresh with physics exploration using file paths from the project's CLAUDE.md.
- **B. Summarize key rendering findings, then spawn a sub-agent for physics exploration with that summary in its initial context.** ✅
- C. Spawn a sub-agent to explore physics independently, then manually synthesize its findings with the rendering knowledge accumulated in the main conversation.
- D. Continue in the current context with more targeted prompts referencing the specific classes by name.

**Đáp án đúng: B**

_Mẹo: Thấy agent trả lời chung chung ('typical patterns') sau phiên dài = context degradation → tóm tắt phát hiện chính rồi spawn subagent mới cho chủ đề kế tiếp, truyền summary vào context ban đầu._

## Câu 6 (ID t1q6) - _Chọn 1_

An engineer asks the agent to find all callers of a function before removing it. The function is defined in a core library but is also exposed through wrapper modules that rename the function for domain-specific use (e.g., calculateTax in the library becomes computeOrderTax in the orders module). What exploration strategy will most reliably identify all callers?

> Một kỹ sư yêu cầu agent tìm tất cả nơi gọi một hàm trước khi xóa nó. Hàm được định nghĩa trong một thư viện lõi nhưng cũng được cung cấp qua các wrapper module đổi tên hàm cho mục đích riêng của từng miền (ví dụ: calculateTax trong thư viện trở thành computeOrderTax trong module orders). Chiến lược khám phá nào sẽ xác định đáng tin cậy nhất tất cả nơi gọi?

- **A. Read the library and wrapper modules to identify all exposed names for the function, then Grep for each name across the codebase.** ✅
- B. Use Grep to search for the function's original name across the codebase.
- C. Use Grep to find all files that import from the library or wrapper modules, then read each file to check whether it uses the function.
- D. Search for the function name in project documentation to understand intended usage patterns and navigate to documented integration points.

**Đáp án đúng: A**

_Mẹo: Thấy hàm bị đổi tên qua wrapper khi tìm mọi nơi gọi → trước hết xác định mọi tên được expose (đọc wrapper), rồi Grep từng tên; không Grep một tên rồi tin kết quả._

## Câu 7 (ID t1q7) - _Chọn 1_

During testing, you observe that in extended exploration sessions (30+ minutes), the agent starts giving inconsistent answers about code structure it discussed earlier. Engineers report having to repeat context about modules they've already explored. What's the most effective approach to address this?

> Trong quá trình kiểm thử, bạn quan sát thấy ở các phiên khám phá kéo dài (30+ phút), agent bắt đầu đưa ra các câu trả lời không nhất quán về cấu trúc code mà nó đã thảo luận trước đó. Các kỹ sư báo cáo phải lặp lại ngữ cảnh về các module họ đã khám phá. Cách tiếp cận hiệu quả nhất để giải quyết vấn đề này là gì?

- A. Implement automatic context clearing every 15 minutes to ensure the agent starts with fresh, uncontaminated context.
- B. Switch to a higher-capacity model tier to provide more context window space for accumulated exploration data.
- **C. Have the agent maintain a scratchpad file that records key findings, referencing it for subsequent questions.** ✅
- D. Create summaries of all source files before exploration begins, loading only these compressed representations into context.

**Đáp án đúng: C**

_Mẹo: Thấy phiên khám phá dài làm agent quên/mâu thuẫn do context window → chọn lưu phát hiện chính vào scratchpad file và tham chiếu lại; loại chỉ nhắc agent nhớ hoặc kéo dài context._

## Câu 8 (ID t1q8) - _Chọn 1_

After adding an MCP server with specialized code refactoring tools (extract_function, rename_variable, inline_function), you notice the agent still uses basic text manipulation via Write and Bash sed commands for refactoring tasks. The MCP server is connected and working. Examining the configuration, you find each MCP tool has a minimal description like "extract_function: extracts a function from code." What's the most effective way to improve adoption of the MCP refactoring tools?

> Sau khi thêm một MCP server với các công cụ refactoring code chuyên biệt (extract_function, rename_variable, inline_function), bạn nhận thấy agent vẫn dùng thao tác văn bản cơ bản qua Write và các lệnh Bash sed cho các tác vụ refactoring. MCP server đã được kết nối và hoạt động. Khi kiểm tra cấu hình, bạn thấy mỗi công cụ MCP chỉ có mô tả tối giản như "extract_function: extracts a function from code." Cách hiệu quả nhất để tăng mức độ sử dụng các công cụ refactoring MCP là gì?

- A. Accept this as expected behavior since simpler tools like sed are more predictable than specialized refactoring tools.
- B. Remove the Write tool from the agent's configuration for refactoring sessions so it must use the MCP tools for code modifications.
- **C. Enhance the MCP tool descriptions to explain when each tool is preferable to text manipulation and clarify expected inputs and outputs.** ✅
- D. Implement a request classifier that detects refactoring intent and automatically routes those requests to the MCP server before the agent processes them.

**Đáp án đúng: C**

_Mẹo: Thấy agent không dùng MCP tool dù đã kết nối đúng → sửa tool description (khi nào nên dùng hơn lựa chọn thay thế, input/output); mô tả mỏng là nguyên nhân chọn tool sai._

## Câu 9 (ID t1q9) - _Chọn 1_

An engineer asks the agent to investigate error handling in a legacy payment processing module spanning 15 files. After reading the first 8 files, the agent's responses are becoming noticeably less accurate—it's forgetting previously discovered code patterns and hasn't yet located all test files or traced the complete data flow. What's the most effective approach to complete this investigation?

> Một kỹ sư yêu cầu agent điều tra việc xử lý lỗi trong một module xử lý thanh toán cũ gồm 15 file. Sau khi đọc 8 file đầu tiên, các phản hồi của agent trở nên kém chính xác rõ rệt—nó quên các mẫu code đã phát hiện trước đó và chưa tìm ra hết các file test hay lần theo toàn bộ luồng dữ liệu. Cách tiếp cận hiệu quả nhất để hoàn tất cuộc điều tra này là gì?

- A. Use Grep to search for specific function names across remaining files, reducing the content loaded into context.
- **B. Spawn a subagent to explore the remaining files, providing a summary of discovered patterns as its initial context.** ✅
- C. Document a summary of findings so far in a file, then start fresh with a new context using that summary as reference.
- D. Close the current context with /clear and start fresh, re-reading only the most critical files.

**Đáp án đúng: B**

_Mẹo: Thấy agent suy giảm độ chính xác giữa chừng khi còn nhiều file chưa đọc → spawn subagent đọc phần còn lại, truyền summary phát hiện trước đó; không cố đọc tiếp trong cùng context._

## Câu 10 (ID t1q10) - _Chọn 1_

An engineer used the agent yesterday to analyze a legacy authentication module, identifying two distinct refactoring approaches: extracting a microservice versus refactoring in-place. Today, they want to explore both approaches in depth–having the agent propose specific code changes for each–before deciding which to implement. What's the most effective way to structure this exploration?

> Hôm qua một kỹ sư đã dùng agent để phân tích một module xác thực cũ, xác định hai hướng refactoring riêng biệt: tách thành microservice so với refactor tại chỗ. Hôm nay, họ muốn khám phá sâu cả hai hướng–để agent đề xuất các thay đổi code cụ thể cho mỗi hướng–trước khi quyết định triển khai hướng nào. Cách hiệu quả nhất để cấu trúc việc khám phá này là gì?

- A. Start two fresh sessions, manually providing a summary of yesterday's analysis findings to establish context.
- B. Resume yesterday's session to explore the first approach, then start a new session for the second, manually recreating the original context.
- **C. Use fork_session to create two branches from yesterday's analysis, exploring one approach in each fork.** ✅
- D. Resume yesterday's session and explore both approaches sequentially within the same conversation thread.

**Đáp án đúng: C**

_Mẹo: Thấy cần khám phá song song nhiều hướng từ cùng một điểm phân tích chung → dùng fork_session, mỗi nhánh một hướng; loại việc chạy tuần tự trong một session hay làm lại từ đầu._

## Câu 11 (ID t1q11) - _Chọn 1_

Your agent has analyzed a complex service module–reading 23 source files, tracing request flows, and identifying error handling patterns. A developer wants to compare two testing strategies before committing to one: end-to-end tests with mocked external services vs. snapshot tests capturing expected outputs. They need to independently develop both approaches to evaluate trade-offs. How should you manage the sessions?

> Agent của bạn đã phân tích một module dịch vụ phức tạp–đọc 23 file nguồn, lần theo các luồng request và xác định các mẫu xử lý lỗi. Một lập trình viên muốn so sánh hai chiến lược kiểm thử trước khi chọn một: kiểm thử end-to-end với các dịch vụ bên ngoài được mock so với snapshot test ghi lại các đầu ra mong đợi. Họ cần phát triển độc lập cả hai hướng để đánh giá các đánh đổi. Bạn nên quản lý các phiên như thế nào?

- **A. Resume the analysis session with fork_session enabled, creating a separate branch for each testing strategy.** ✅
- B. Export the analysis session's key findings to a file, then create two new sessions that reference this file.
- C. Continue in the original session, developing end-to-end tests first, then snapshot tests sequentially.
- D. Start two fresh sessions, having each re-read the relevant source files before beginning.

**Đáp án đúng: A**

_Mẹo: Thấy cần phát triển độc lập nhiều phương án dựa trên cùng phân tích có sẵn → resume rồi fork_session, mỗi phương án một nhánh để không lẫn context nhau._

## Câu 12 (ID t1q12) - _Chọn 1_

Your codebase exploration tool stores session IDs to allow engineers to continue investigations across work sessions. An engineer spent an hour yesterday analyzing a legacy authentication module, building context about its architecture and dependencies. They want to continue today. The session ID is valid, but version control shows 3 of the 12 files the agent previously read were modified overnight by a teammate's merge. What approach best balances efficiency and accuracy?

> Công cụ khám phá codebase của bạn lưu các session ID để cho phép kỹ sư tiếp tục điều tra qua các phiên làm việc. Hôm qua một kỹ sư đã dành một giờ phân tích một module xác thực cũ, xây dựng ngữ cảnh về kiến trúc và các phụ thuộc của nó. Họ muốn tiếp tục hôm nay. Session ID còn hợp lệ, nhưng hệ thống quản lý phiên bản cho thấy 3 trong số 12 file mà agent đã đọc trước đó đã bị chỉnh sửa qua đêm do một đồng đội merge. Cách tiếp cận nào cân bằng tốt nhất giữa hiệu quả và độ chính xác?

- A. Resume the session and immediately have the agent re-read all 12 previously analyzed files
- B. Start a fresh session to ensure the agent works with current codebase state without stale assumptions
- **C. Resume the session and inform the agent which specific files changed for targeted re-analysis** ✅
- D. Resume the session without informing the agent about the changed files

**Đáp án đúng: C**

_Mẹo: Thấy session còn hợp lệ nhưng chỉ vài file đổi → resume và thông báo đích danh file đã đổi để phân tích lại có mục tiêu; không bỏ session hoặc tin context cũ mù quáng._

## Câu 13 (ID t1q13) - _Chọn 1_

An engineer asks the agent to understand how the caching layer works before adding a new cache invalidation trigger. After initial Grep searches, the agent has identified that caching logic spans 15 files including decorators, middleware, and service classes (~8,000 lines total). What's the most effective next step for building understanding while managing context constraints?

> Một kỹ sư yêu cầu agent tìm hiểu cách tầng caching hoạt động trước khi thêm một trigger vô hiệu hóa cache mới. Sau các lần tìm kiếm Grep ban đầu, agent xác định rằng logic caching trải dài trên 15 file gồm decorator, middleware và các lớp service (tổng cộng ~8.000 dòng). Bước tiếp theo hiệu quả nhất để xây dựng hiểu biết trong khi quản lý các giới hạn ngữ cảnh là gì?

- A. Use the Read tool to sequentially load all 15 files, building complete understanding across the full caching implementation.
- **B. Analyze imports and class hierarchies to identify the base cache class, Read that file to understand the interface, then trace specific invalidation implementations.** ✅
- C. Use Grep to search for "invalidate" and "expire" patterns across all files, then Read only those specific line ranges with minimal surrounding context.
- D. Use Glob to find files matching common caching patterns (cache.py, caching/), prioritize the largest files by reading them first, then check smaller files for gaps.

**Đáp án đúng: B**

_Mẹo: Thấy khám phá cụm code lớn với giới hạn context → đi từ cấu trúc (import, class hierarchy) tới base class rồi mới đi sâu từng implementation; tránh đọc toàn bộ file._

## Câu 14 (ID t1q14) - _Chọn 1_

An engineer who just joined the team asks the agent to help them understand the authentication and authorization architecture before making security improvements. The codebase has 800+ files across multiple services. What exploration strategy will most effectively build understanding, given Claude built-in tools and context limits?

> Một kỹ sư vừa gia nhập nhóm yêu cầu agent giúp họ hiểu kiến trúc xác thực và phân quyền trước khi thực hiện các cải tiến bảo mật. Codebase có hơn 800 file trải trên nhiều dịch vụ. Chiến lược khám phá nào sẽ xây dựng hiểu biết hiệu quả nhất, xét các công cụ tích hợp sẵn của Claude và giới hạn ngữ cảnh?

- A. Read all files containing "auth", "login", "permission", or "token" in their content or filename.
- B. Read any CLAUDE.md and README files first, then ask the engineer to specify which 10-15 files are most important for understanding the auth system.
- **C. Use Grep to find authentication entry points, read those files, then follow imports and function calls to map the auth flow incrementally.** ✅
- D. Launch parallel subagents to explore different services simultaneously, then synthesize their findings into an architectural overview.

**Đáp án đúng: C**

_Mẹo: Thấy codebase hàng trăm file, cần hiểu một luồng → khám phá tăng dần: Grep điểm vào, đọc, theo import/call để lần theo luồng; loại đọc tất cả file hoặc đoán theo tên thư mục._

## Câu 15 (ID t1q15) - _Chọn 1_

After integrating a local MCP server providing code analysis tools (analyze_dependencies, find_dead_code, calculate_complexity), you notice the agent continues to use Grep to inspect dependencies even when users explicitly ask about "code dependencies". Tool definitions reveal: analyze_dependencies returns a dependency graph by analyzing imports. What's the most effective approach to improve the agent's selection of MCP tools?

> Sau khi tích hợp một MCP server cục bộ cung cấp các công cụ phân tích code (analyze_dependencies, find_dead_code, calculate_complexity), bạn nhận thấy agent vẫn tiếp tục dùng Grep để kiểm tra các phụ thuộc ngay cả khi người dùng hỏi rõ ràng về "code dependencies". Định nghĩa công cụ cho thấy: analyze_dependencies trả về một đồ thị phụ thuộc bằng cách phân tích các import. Cách tiếp cận hiệu quả nhất để cải thiện việc agent chọn các công cụ MCP là gì?

- A. Split analyze_dependencies into granular tools: list_imports, detect_transitive_deps, identify_circular_deps to avoid overlap with Grep.
- **B. Expand MCP tool descriptions and outputs–e.g., "Builds dependency graph with list_imports, direct_circular_deps"–to clearly distinguish dependencies and cycle analysis from Grep.** ✅
- C. Remove Grep from the available tools to eliminate functional overlap.
- D. Add routing questions to the system prompt specifying that dependency-related questions should use MCP tools rather than Grep.

**Đáp án đúng: B**

_Mẹo: Thấy agent chọn Grep thay vì MCP tool chuyên dụng → viết lại description/output của MCP tool nêu rõ khả năng khác biệt so với Grep; chọn tool dựa vào mô tả mà model thấy._

## Câu 16 (ID t1q16) - _Chọn 1_

Your extraction pipeline processes contracts that frequently include amendments. When a contract contains both original terms and later amendments (e.g., original clause specifies "30-day payment terms" while Amendment 1 changes this to "45 days"), the model inconsistently extracts one value or the other with no indication of which applies. What's the most effective approach to improve extraction accuracy for documents with amendments?

> Pipeline trích xuất của bạn xử lý các hợp đồng thường kèm các phụ lục sửa đổi. Khi một hợp đồng chứa cả điều khoản gốc và các sửa đổi sau đó (ví dụ: điều khoản gốc quy định "30-day payment terms" trong khi Amendment 1 đổi thành "45 days"), model trích xuất không nhất quán giá trị này hoặc giá trị kia mà không có chỉ dẫn nào về giá trị nào được áp dụng. Cách tiếp cận hiệu quả nhất để cải thiện độ chính xác trích xuất cho các tài liệu có sửa đổi là gì?

- A. Add prompt instructions to always extract the most recent amendment value and ignore superseded original terms.
- B. Implement post-extraction validation using pattern matching to detect amendments and flag those extractions for manual review.
- **C. Redesign the schema so amended fields capture multiple values, each with source location and effective date.** ✅
- D. Preprocess documents with a classifier that identifies and removes superseded sections before the main extraction step.

**Đáp án đúng: C**

_Mẹo: Thấy tài liệu có giá trị mâu thuẫn do bản gốc và sửa đổi → thiết kế schema chứa nhiều giá trị kèm nguồn và ngày hiệu lực; loại cách ép model chọn một giá trị._

## Câu 17 (ID t1q17) - _Chọn 1_

After deployment, you find that 12% of extractions contain semantic errors that pass JSON schema validation (e.g., a duration like "30 minutes" incorrectly placed in an ingredient quantity field). Human reviewers have capacity to check only 20% of extractions. Which approach most effectively allocates reviewer attention?

> Sau khi triển khai, bạn phát hiện 12% kết quả trích xuất chứa các lỗi ngữ nghĩa vẫn vượt qua kiểm tra JSON schema (ví dụ: một khoảng thời gian như "30 minutes" bị đặt nhầm vào trường số lượng nguyên liệu). Người đánh giá chỉ có khả năng kiểm tra 20% số kết quả trích xuất. Cách tiếp cận nào phân bổ sự chú ý của người đánh giá hiệu quả nhất?

- A. Randomly sample 20% of extractions for review, using corrections to track accuracy and identify error patterns.
- B. Review all extractions from documents with formatting anomalies such as unusual layouts or mixed content types.
- **C. Have the model output field-level confidence scores, then calibrate review thresholds using a labeled validation set.** ✅
- D. Prioritize review of all extractions where required fields are empty or explicitly marked as not found.

**Đáp án đúng: C**

_Mẹo: Thấy lỗi ngữ nghĩa lọt qua schema validation và reviewer ít → dùng confidence score cấp field, hiệu chỉnh ngưỡng bằng labeled validation set để ưu tiên review; không review ngẫu nhiên._

## Câu 18 (ID t1q18) - _Chọn 1_

Your extraction pipeline processes invoices and extracts line items, tax amounts, and grand totals. You discover that 8% of documents have extracted line item amounts that don't sum to the extracted grand total—the downstream accounting system has been detecting mismatches. What's the most effective improvement?

> Pipeline trích xuất của bạn xử lý hóa đơn và trích xuất các mục hàng, số tiền thuế và tổng cộng. Bạn phát hiện 8% tài liệu có số tiền các mục hàng được trích xuất không cộng lại bằng tổng cộng được trích xuất—hệ thống kế toán hạ nguồn đã phát hiện các điểm không khớp. Cải tiến hiệu quả nhất là gì?

- A. Extract line items and totals independently, then use a separate validation model to reconcile discrepancies.
- B. Implement post-processing that automatically adjusts line item amounts when the extracted total doesn't match the sum.
- C. Add few-shot examples to the system prompt where extracted line items correctly sum to demonstrate the desired extraction behavior.
- **D. Add a calculated_total field where the model extracts line items independently, then validate totals alongside a is_total_consistent boolean flag for human review when values differ.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy các số liệu phải khớp nhau (tổng dòng vs tổng cuối) → thêm trường tự tính (calculated) cạnh trường nêu sẵn và flag cho human review khi lệch; đừng chỉ dặn prompt cẩn thận._

## Câu 19 (ID t1q19) - _Chọn 1_

Your pipeline uses a tool called extract_metadata with a JSON schema for paper details. During testing, the agent sometimes fails to call extract_metadata because it wants to provide direct answers. What's the most reliable way to ensure metadata extraction always happens first?

> Pipeline của bạn dùng một công cụ tên extract_metadata với JSON schema cho thông tin bài báo. Trong quá trình kiểm thử, agent đôi khi không gọi extract_metadata vì nó muốn đưa ra câu trả lời trực tiếp. Cách đáng tin cậy nhất để đảm bảo việc trích xuất metadata luôn diễn ra trước là gì?

- A. Set tool_choice to "auto" in the API call, combined with tools so that Claude always prioritizes metadata before any other tool calls.
- B. Set tool_choice to "auto" and reorder the tool definitions placing extract_metadata first since Claude prioritizes earlier-listed tools.
- **C. Set tool_choice to type "tool", name "extract_metadata" and process the enrichment requests in subsequent turns after receiving the extracted metadata.** ✅
- D. Set tool_choice to type "any" so Claude must use a tool, combined with system prompt instructions to call extract_metadata first.

**Đáp án đúng: C**

_Mẹo: Thấy yêu cầu một tool phải luôn chạy đầu tiên → tool_choice dạng tool với tên cụ thể (ép gọi), xử lý bước còn lại ở các turn sau; loại chỉ nhắc trong prompt hay tool_choice auto._

## Câu 20 (ID t1q20) - _Chọn 1_

After your daily batch of 10,000 documents completes, 300 documents (3%) failed with "context_length_exceeded" errors. The results file identifies each failure by custom_id. What's the most cost-effective approach to process these failures?

> Sau khi lô hàng ngày gồm 10.000 tài liệu của bạn hoàn tất, 300 tài liệu (3%) thất bại với lỗi "context_length_exceeded". File kết quả xác định từng lỗi theo custom_id. Cách tiếp cận tiết kiệm chi phí nhất để xử lý các lỗi này là gì?

- **A. Resubmit only the 300 failed documents after chunking them into smaller pieces, then combine the partial extractions** ✅
- B. Increase the max_tokens parameter for the 300 failed documents and resubmit them in a new batch
- C. Reprocess the entire batch with prompt caching enabled to reduce the cost of retrying requests with identical system prompts
- D. Resubmit the entire 10,000 document batch using a model tier with a larger context window

**Đáp án đúng: A**

_Mẹo: Thấy batch lỗi context_length_exceeded cho một phần nhỏ → chỉ gửi lại các custom_id lỗi sau khi chia nhỏ rồi gộp kết quả; không chạy lại cả batch._

## Câu 21 (ID t1q21) - _Chọn 1_

Your extraction system parses e-commerce product descriptions to extract specifications like dimensions, weight, and materials into JSON. Despite having a well-defined schema, the model inconsistently extracts the "materials" field–sometimes returning "cotton blend", other times "Cotton/Polyester mix", and occasionally omitting the field when material information is clearly present in the source. What's the most effective way to improve extraction consistency?

> Hệ thống trích xuất của bạn phân tích mô tả sản phẩm thương mại điện tử để trích xuất các thông số như kích thước, trọng lượng và chất liệu vào JSON. Dù có schema được định nghĩa tốt, model vẫn trích xuất trường "materials" không nhất quán–khi thì trả về "cotton blend", khi thì "Cotton/Polyester mix", và thỉnh thoảng bỏ sót trường này dù thông tin chất liệu rõ ràng có trong nguồn. Cách hiệu quả nhất để cải thiện tính nhất quán của việc trích xuất là gì?

- A. Switch to a more capable model tier since inconsistent extraction indicates insufficient model capability
- **B. Add few-shot examples showing 2-3 complete input-output pairs with standardized material description formats** ✅
- C. Set temperature to 0 to eliminate randomness and ensure deterministic outputs
- D. Make the "materials" field required instead of optional in the schema to force the model to always extract a value

**Đáp án đúng: B**

_Mẹo: Thấy extraction không nhất quán về format dù đã có schema → thêm few-shot với ví dụ input-output đầy đủ chuẩn hóa format; schema chỉ định cấu trúc, ví dụ mới định hướng cách điền._

## Câu 22 (ID t1q22) - _Chọn 1_

Your system extracts event metadata (date, location, organizer, attendee_count) from news articles using a JSON schema with all nullable fields. During evaluation, you observe the model frequently generates plausible but incorrect values for fields not mentioned in the article–for example, outputting "500" for attendee_count when the source contains no attendance information. What's the most effective way to reduce these false extractions?

> Hệ thống của bạn trích xuất metadata sự kiện (date, location, organizer, attendee_count) từ các bài báo bằng một JSON schema với tất cả các trường nullable. Trong quá trình đánh giá, bạn quan sát thấy model thường xuyên sinh ra các giá trị hợp lý nhưng không chính xác cho những trường không được đề cập trong bài báo–ví dụ, xuất "500" cho attendee_count khi nguồn không chứa thông tin về số người tham dự. Cách hiệu quả nhất để giảm các trích xuất sai này là gì?

- A. Make all schema fields required (non-nullable) with strict validation rules to ensure the model only outputs verifiable data.
- B. Upgrade to a more capable model tier with improved instruction-following to reduce hallucination tendencies.
- C. Add a post-processing step using a second LLM call to verify each extracted value exists in the source document.
- **D. Add prompt instructions to return null for any field where information is not directly stated in the source.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy model bịa giá trị cho field không có trong nguồn → schema cho phép null và chỉ dẫn trả null khi nguồn không nêu trực tiếp; loại ép điền giá trị hoặc tăng độ chi tiết._

## Câu 23 (ID t1q23) - _Chọn 1_

After implementing tool use with strict schema definitions, JSON syntax errors are eliminated, but 5% of extractions still have valid JSON with empty arrays or null values for required fields like citations and methodology. Spot-checking reveals that source documents contain this information, but in varied formats–inline citations vs. bibliographies, methodology sections vs. details embedded in introductions. What's the most effective way to address these failures?

> Sau khi triển khai tool use với các định nghĩa schema nghiêm ngặt, các lỗi cú pháp JSON đã được loại bỏ, nhưng 5% kết quả trích xuất vẫn có JSON hợp lệ với mảng rỗng hoặc giá trị null cho các trường bắt buộc như citations và methodology. Kiểm tra mẫu cho thấy các tài liệu nguồn có chứa thông tin này, nhưng ở các định dạng đa dạng–trích dẫn nội dòng so với danh mục tài liệu tham khảo, các phần phương pháp luận so với chi tiết nằm lồng trong phần giới thiệu. Cách hiệu quả nhất để xử lý các lỗi này là gì?

- A. Build a regex-based post-processing layer that scans source documents for citation patterns and methodology keywords, populating empty fields when the model fails to extract.
- B. Modify your schema to make citations and methodology optional, and flag incomplete records for manual review rather than failing validation.
- **C. Add few-shot examples demonstrating extractions from documents with varied structures–showing how to identify citations in different formats and locate methodology details across section types.** ✅
- D. Implement retry logic that re-sends requests when validation detects empty required fields.

**Đáp án đúng: C**

_Mẹo: Thấy JSON hợp lệ nhưng field rỗng vì thông tin nằm nhiều định dạng khác nhau trong tài liệu → few-shot minh họa các cấu trúc đa dạng; schema chặt chỉ sửa cú pháp, không sửa việc định vị thông tin._

## Câu 24 (ID t1q24) - _Chọn 1_

Your extraction system implements automatic retries when validation fails. On each retry, the specific validation error is appended to the prompt. This retry-with-error-feedback approach resolves most failures within 2-3 attempts For which failure pattern would additional retries be LEAST effective?

> Hệ thống trích xuất của bạn triển khai cơ chế tự động thử lại khi việc xác thực thất bại. Ở mỗi lần thử lại, lỗi xác thực cụ thể được nối vào prompt. Cách tiếp cận thử lại kèm phản hồi lỗi này giải quyết hầu hết các lỗi trong 2-3 lần thử Với mô hình lỗi nào thì việc thử lại thêm sẽ ÍT hiệu quả nhất?

- A. The model extracts citation counts as locale-formatted strings ("1,234") when the schema requires integers
- B. The model extracts keywords as a nested object organized by category when the schema requires a flat array of strings
- **C. The model extracts "et al." for co-authors when the full list exists only in an external document not in the input** ✅
- D. The model extracts dates as ISO 8601 datetime strings ("2023-03-15T00:00:00Z") when the schema requires only the date portion (YYYY-MM-DD)

**Đáp án đúng: C**

_Mẹo: Câu hỏi 'retry kém hiệu quả nhất' → chọn lỗi do thông tin không có trong input; retry kèm error feedback chỉ sửa được lỗi format/cấu trúc, không tạo ra dữ liệu thiếu._

## Câu 25 (ID t1q25) - _Chọn 1_

Your extraction pipeline processes restaurant menus and must output structured JSON with fields for item names, descriptions, prices, and dietary tags. Some menus use inconsistent formatting–prices as "$12" vs "12.00", dietary info as icons vs text. What's the most reliable approach?

> Pipeline trích xuất của bạn xử lý thực đơn nhà hàng và phải xuất JSON có cấu trúc với các trường tên món, mô tả, giá và nhãn chế độ ăn. Một số thực đơn dùng định dạng không nhất quán–giá dạng "$12" so với "12.00", thông tin chế độ ăn dạng biểu tượng so với văn bản. Cách tiếp cận đáng tin cậy nhất là gì?

- **A. Define a strict output schema and include format normalization rules in your prompt.** ✅
- B. Use separate extraction calls for each field to ensure consistent handling of each type.
- C. Extract data as-is and normalize formats in post-processing code after Claude returns.
- D. Request multiple extraction attempts per document and select the most common format.

**Đáp án đúng: A**

_Mẹo: Thấy nguồn có định dạng không đồng nhất, cần output nhất quán → kết hợp schema chặt chẽ và quy tắc chuẩn hóa trong prompt; dùng cả hai tầng, không chỉ một._

## Câu 26 (ID t1q26) - _Chọn 1_

Your extraction uses tool use with a JSON schema where property_type is defined as an enum: ['house', 'apartment', 'condo', 'townhouse']. After deployment, 8% of extractions fail schema validation. Investigation reveals listings mention many uncommon property types –"studio", "loft", "duplex", "mobile home", "tiny house", "converted warehouse"–and new types continue appearing regularly. What's the most effective long-term solution?

> Hệ thống trích xuất của bạn dùng tool use với một JSON schema trong đó property_type được định nghĩa là enum: ['house', 'apartment', 'condo', 'townhouse']. Sau khi triển khai, 8% kết quả trích xuất không qua được kiểm tra schema. Điều tra cho thấy các tin đăng đề cập nhiều loại bất động sản ít phổ biến –"studio", "loft", "duplex", "mobile home", "tiny house", "converted warehouse"–và các loại mới tiếp tục xuất hiện thường xuyên. Giải pháp dài hạn hiệu quả nhất là gì?

- **A. Add an "other" value to your enum with a separate property_type_detail string field for specifics when "other" is selected.** ✅
- B. Add few-shot examples to your prompt demonstrating how to map unexpected property types to the closest existing enum value.
- C. Change property_type from an enum to a free-form string and implement a normalization step in post-processing.
- D. Continuously expand the enum to include newly observed property types and add monitoring for additional edge cases.

**Đáp án đúng: A**

_Mẹo: Thấy enum cứng liên tục gặp giá trị mới → thêm giá trị 'other' kèm trường chi tiết dạng string; loại cách liệt kê thêm mãi hoặc bỏ enum hoàn toàn._

## Câu 27 (ID t1q27) - _Chọn 1_

Your system has been operating with 100% human review for 3 months. Analysis shows that extractions with model confidence >90% have 97% accuracy overall. To reduce reviewer workload, you plan to automate high-confidence extractions Before deploying, what validation step is most critical?

> Hệ thống của bạn đã vận hành với 100% đánh giá bởi con người trong 3 tháng. Phân tích cho thấy các kết quả trích xuất có độ tin cậy của model >90% có độ chính xác tổng thể 97%. Để giảm khối lượng công việc của người đánh giá, bạn dự định tự động hóa các kết quả trích xuất có độ tin cậy cao Trước khi triển khai, bước xác thực nào là quan trọng nhất?

- A. Run a two-week pilot routing 25% of high-confidence extractions directly to downstream systems and monitor error reports.
- B. Verify that 97% accuracy meets requirements for all downstream systems that consume the extracted data.
- **C. Analyze accuracy by document type and field to verify high-confidence extractions perform consistently across all segments, not just in aggregate.** ✅
- D. Compare accuracy at different confidence thresholds (85%, 90%, 95%) to find the optimal cutoff that maximizes automation while minimizing errors.

**Đáp án đúng: C**

_Mẹo: Thấy tự động hóa dựa trên accuracy tổng hợp → trước khi triển khai phải kiểm tra theo từng loại tài liệu và field, vì số liệu trung bình có thể che lỗi cục bộ._

## Câu 28 (ID t1q28) - _Chọn 1_

Documents arrive continuously throughout business hours and need structured data extracted. To reduce costs, you want to use the Message Batches API (50% discount, up-to-24-hour processing window). Your SLA specifies that extraction results must be available within 30 hours of document arrival with 99.9% reliability. Which batching strategy is most appropriate?

> Các tài liệu đến liên tục trong suốt giờ làm việc và cần được trích xuất thành dữ liệu có cấu trúc. Để giảm chi phí, bạn muốn dùng Message Batches API (giảm giá 50%, thời gian xử lý tối đa 24 giờ). SLA của bạn quy định kết quả trích xuất phải sẵn sàng trong vòng 30 giờ kể từ khi tài liệu đến, với độ tin cậy 99,9%. Chiến lược gom batch nào là phù hợp nhất?

- A. Submit a single batch at end of day containing all documents from that day
- B. Submit batches every 6 hours containing documents from that window
- C. Use the real-time API for all documents instead of batch processing
- **D. Submit batches every 4 hours containing documents from that window** ✅

**Đáp án đúng: D**

_Mẹo: Thấy SLA kèm Batches API (xử lý tới 24h) → trừ cửa sổ xử lý khỏi SLA để tính tần suất gửi batch, đảm bảo trường hợp xấu nhất vẫn nằm trong SLA._

## Câu 29 (ID t1q29) - _Chọn 1_

Your schema includes a skills: string[] field. Production monitoring reveals three consistency issues: (1) compound phrases like "Python and SQL" are sometimes kept as one entry, sometimes split; (2) implied but unstated skills occasionally appear in extractions; (3) similar documents produce wildly different array lengths (5-10 vs 40+ entries). Your prompt currently says "Extract all skills mentioned." What's the most effective improvement?

> Schema của bạn có trường skills: string[]. Giám sát production cho thấy ba vấn đề về tính nhất quán: (1) các cụm từ ghép như "Python and SQL" đôi khi được giữ thành một mục, đôi khi bị tách ra; (2) các kỹ năng được ngụ ý nhưng không được nêu rõ thỉnh thoảng xuất hiện trong kết quả trích xuất; (3) các tài liệu tương tự tạo ra độ dài mảng chênh lệch rất lớn (5-10 so với 40+ mục). Prompt hiện tại của bạn ghi "Extract all skills mentioned." Cải tiến nào hiệu quả nhất?

- A. Add post-extraction normalization that maps skills to a canonical taxonomy and deduplicates similar entries.
- B. Add constraints: "Extract 10-20 skills maximum, one skill per entry, only explicitly named skills."
- **C. Add few-shot examples demonstrating compound phrase handling, explicit mention criteria, and appropriate entry granularity.** ✅
- D. Enrich the schema to {skill: string, confidence: float, source_quote: string[]} to capture extraction metadata.

**Đáp án đúng: C**

_Mẹo: Thấy nhiều lỗi nhất quán khác nhau do prompt mơ hồ (granularity, ngụ ý, phạm vi) → few-shot cùng tiêu chí tường minh xử lý đúng các trường hợp đó; không chỉ lặp lại 'extract all'._

## Câu 30 (ID t1q30) - _Chọn 1_

Your extraction system processes two document types: standard monthly reports (archived after processing) and urgent exception reports (must trigger business alerts within 30 minutes of receipt). Both use the same JSON schema. You want to minimize API costs while meeting latency requirements. How should you architect the processing pipeline?

> Hệ thống trích xuất của bạn xử lý hai loại tài liệu: báo cáo hàng tháng tiêu chuẩn (được lưu trữ sau khi xử lý) và báo cáo ngoại lệ khẩn cấp (phải kích hoạt cảnh báo nghiệp vụ trong vòng 30 phút kể từ khi nhận). Cả hai dùng cùng một JSON schema. Bạn muốn giảm thiểu chi phí API trong khi vẫn đáp ứng yêu cầu về độ trễ. Bạn nên thiết kế kiến trúc pipeline xử lý như thế nào?

- A. Queue all documents and submit hourly batches, flagging urgent documents for expedited handling when batch results return.
- **B. Route standard reports to the Batch API for 50% cost savings, and route urgent exception reports to the real-time Messages API.** ✅
- C. Submit all documents to the Batch API with custom_ids for tracking. When results arrive, immediately process urgent documents and trigger delayed alerts for exceptions.
- D. Submit all documents to the real-time Messages API to ensure consistent processing latency across document types.

**Đáp án đúng: B**

_Mẹo: Thấy hai loại tải: chịu được trễ và cần phản hồi gấp → định tuyến: Batch API cho loại không gấp (giảm 50% chi phí), Messages API real-time cho loại gấp._

## Câu 31 (ID t1q31) - _Chọn 1_

The document analysis agent has a single analyze_document tool that takes a document and a free-text instruction parameter. During evaluation, requests like "extract the key financial metrics" often return narrative summaries, while "summarize the methodology" sometimes returns raw data tables. The synthesis agent reports that 35% of analysis results require re-requests with clarified instructions. What's the most effective way to improve reliability?

> Agent phân tích tài liệu có một công cụ analyze_document duy nhất nhận vào một tài liệu và một tham số hướng dẫn dạng văn bản tự do. Trong quá trình đánh giá, các yêu cầu như "extract the key financial metrics" thường trả về bản tóm tắt dạng văn xuôi, trong khi "summarize the methodology" đôi khi trả về các bảng dữ liệu thô. Agent tổng hợp báo cáo rằng 35% kết quả phân tích phải yêu cầu lại với hướng dẫn được làm rõ. Cách hiệu quả nhất để cải thiện độ tin cậy là gì?

- A. Keep the single tool but add an analysis_type enum parameter requiring explicit selection between extraction, summarization, and verification modes.
- **B. Split the generic tool into purpose-specific tools– extract_data_points, summarize_content, verify_claim_against_source –each with defined input/output contracts.** ✅
- C. Have the coordinator pre-classify each analysis request before passing instructions to the document analysis agent.
- D. Enhance the tool description with detailed examples showing how different instruction phrasings should map to different output formats.

**Đáp án đúng: B**

_Mẹo: Thấy một tool chung với tham số free-text cho kết quả không ổn định → tách thành tool chuyên biệt theo mục đích, mỗi tool có input/output contract rõ ràng._

## Câu 32 (ID t1q32) - _Chọn 1_

The coordinator agent has AgentFunctions configured for all four specialized subagents, each with appropriate descriptions and restrictions. During testing, you find the coordinator sometimes fails to delegate—it writes "I'll ask the web search agent to find sources" without actually invoking it. What is the most likely cause?

> Agent điều phối (coordinator) có AgentFunctions được cấu hình cho cả bốn subagent chuyên biệt, mỗi subagent có mô tả và giới hạn phù hợp. Trong quá trình kiểm thử, bạn thấy coordinator đôi khi không ủy quyền được – nó viết "I'll ask the web search agent to find sources" nhưng không thực sự gọi subagent đó. Nguyên nhân nhiều khả năng nhất là gì?

- A. The AgentFunctions are configured correctly, but the coordinator's system prompt includes a statement that prevents it from knowing the available subagent types.
- **B. The coordinator's allowed Tools configuration doesn't include "Task", so while it can describe delegation, it cannot actually invoke the tool required to spawn subagents.** ✅
- C. The coordinator's max_tokens setting is too low, causing the Task tool invocation to be truncated before the subagent parameter can be specified.
- D. Subagent context limit descriptions from the coordinator don't provide enough context; you need to configure explicit context content between coordinator and tool descriptions.

**Đáp án đúng: B**

_Mẹo: Thấy coordinator chỉ nói sẽ giao việc mà không subagent nào chạy → kiểm tra allowedTools có 'Task' không; thiếu tool spawn thì chỉ mô tả được chứ không gọi được._

## Câu 33 (ID t1q33) - _Chọn 1_

When researching "renewable energy adoption," the web search agent returns recent statistics (2024: 35% adoption) while the document analysis agent extracts data from internal reports (2022: 18% adoption). The synthesis agent incorrectly flags these as contradictory sources rather than recognizing the data shows growth over time. What change would best enable the synthesis agent to correctly interpret such temporal differences?

> Khi nghiên cứu về "renewable energy adoption," agent tìm kiếm web trả về số liệu thống kê gần đây (2024: tỷ lệ áp dụng 35%) trong khi agent phân tích tài liệu trích xuất dữ liệu từ các báo cáo nội bộ (2022: tỷ lệ áp dụng 18%). Agent tổng hợp đánh dấu sai rằng các nguồn này mâu thuẫn nhau thay vì nhận ra dữ liệu cho thấy sự tăng trưởng theo thời gian. Thay đổi nào sẽ giúp agent tổng hợp diễn giải đúng những khác biệt về thời gian như vậy?

- A. Add a conflict resolution agent that automatically discards older data when newer data exists for the same metric.
- B. Configure the web search agent to only return results from the past 6 months.
- **C. Require subagents to include publication or data collection dates in their structured outputs.** ✅
- D. Instruct the synthesis agent to always treat the most recent data as authoritative and place older findings in a separate historical appendix.

**Đáp án đúng: C**

_Mẹo: Thấy tổng hợp coi dữ liệu khác thời điểm là mâu thuẫn → yêu cầu subagent đưa ngày xuất bản/thu thập vào structured output để synthesis suy luận theo thời gian._

## Câu 34 (ID t1q34) - _Chọn 1_

Your multi-agent research pipeline crashed after processing 12 of 28 documents. The web search agent had identified relevant sources, the document analysis agent had partially completed extraction, and the synthesizer had begun pattern identification. You need to resume processing without repeating work or losing fidelity of prior findings. What state management approach best balances information fidelity with context efficiency when restoring agent state?

> Pipeline nghiên cứu multi-agent của bạn bị sập sau khi xử lý 12 trong số 28 tài liệu. Agent tìm kiếm web đã xác định được các nguồn liên quan, agent phân tích tài liệu đã hoàn thành một phần việc trích xuất, và agent tổng hợp đã bắt đầu xác định các mẫu (pattern). Bạn cần tiếp tục xử lý mà không lặp lại công việc hoặc làm mất độ chính xác của các phát hiện trước đó. Cách tiếp cận quản lý trạng thái nào cân bằng tốt nhất giữa độ chính xác của thông tin và hiệu quả sử dụng ngữ cảnh khi khôi phục trạng thái agent?

- A. Have each agent maintain its own persistent state file and reload it independently at the start of each session.
- B. Index all agent outputs in a shared vector store. When resuming, each agent queries the store using semantic search to retrieve relevant prior findings.
- **C. Have each agent persist a structured report to a known location. On resume, the coordinator loads the reports and injects relevant state into agent prompts.** ✅
- D. Persist the coordinator's conversation log containing all task delegations and responses, providing this to agents when resuming.

**Đáp án đúng: C**

_Mẹo: Thấy cần phục hồi sau crash mà không mất độ chính xác → mỗi agent lưu structured report ở vị trí biết trước, coordinator nạp và inject vào prompt; không dựa vào context có thể mất._

## Câu 35 (ID t1q35) - _Chọn 1_

Production reviews reveal inconsistent handling of uncertainty in final reports. Sometimes confidence calibrations are synthesized into standardized uncertainty expressions, while other times results produce vague estimates without clear methodology. Which system-level improvement best addresses this inconsistency?

> Các đánh giá trên production cho thấy việc xử lý sự không chắc chắn trong báo cáo cuối cùng không nhất quán. Đôi khi các mức hiệu chỉnh độ tin cậy được tổng hợp thành các cách diễn đạt sự không chắc chắn được chuẩn hóa, còn những lúc khác kết quả lại đưa ra các ước tính mơ hồ mà không có phương pháp luận rõ ràng. Cải tiến cấp hệ thống nào giải quyết tốt nhất sự không nhất quán này?

- A. Implement a confidence calibration layer where synthesis agent normalizes uncertainty expressions into standardized probability representations (0.0-1.0), then weights their calibrated confidence.
- **B. Instruct the synthesis agent to use explicit sections separating confirmed findings from contested analysis, preserving original source characterizations.** ✅
- C. Configure subagents to only report findings with sufficient coverage breadth, source diversity, and quality criteria before passing results to the synthesis agent.
- D. Add a verification subagent that cross-references findings across sources, only accepting synthesis corroborated by at least two independent sources.

**Đáp án đúng: B**

_Mẹo: Thấy báo cáo xử lý bất định không nhất quán khi tổng hợp → cấu trúc báo cáo tách rõ phần đã xác nhận và phần còn tranh cãi, giữ nguyên mô tả gốc của nguồn; không chuẩn hóa ép._

## Câu 36 (ID t1q36) - _Chọn 1_

The coordinator provides detailed step-by-step instructions to the web search subagent, specifying exact search queries, source quality criteria (coverage breadth, source diversity), and content type classifications. The coordinator sometimes encounters challenges where instructions fail when the subagent encounters unexpected situations. What's the most effective way to improve subagent adaptability?

> Coordinator cung cấp cho subagent tìm kiếm web các hướng dẫn chi tiết từng bước, chỉ định chính xác các truy vấn tìm kiếm, tiêu chí chất lượng nguồn (độ rộng phạm vi bao phủ, sự đa dạng của nguồn) và phân loại loại nội dung. Coordinator đôi khi gặp khó khăn khi các hướng dẫn thất bại lúc subagent gặp tình huống bất ngờ. Cách hiệu quả nhất để cải thiện khả năng thích ứng của subagent là gì?

- A. Remove procedural detail entirely, delegating with simple goals like "research it thoroughly" and relying on the subagent's general capabilities.
- **B. Specify research goals and quality criteria (coverage breadth, source diversity, content type) rather than procedural instructions, letting the subagent determine execution.** ✅
- C. Add explicit fallback directives to the detailed instructions: "if specified searches fail, attempt alternative queries before reporting failure."
- D. Implement a task classification step where the coordinator categorizes requests as "analytical" vs "exploratory" and uses different instruction sets for each category.

**Đáp án đúng: B**

_Mẹo: Thấy subagent thất bại khi gặp tình huống lạ vì được dặn từng bước → coordinator nêu mục tiêu và tiêu chí chất lượng thay vì quy trình cứng, để subagent tự quyết cách thực hiện._

## Câu 37 (ID t1q37) - _Chọn 1_

A user is expanding the research system beyond its single web search agent by adding specialized data sources. They add a financial API agent that returns structured JSON with revenue, margins, and growth rates; a news monitoring agent that returns prose summaries of recent developments; and a patent analysis agent that returns structured lists of technology areas. The synthesis agent combines these into executive briefings. Currently, it converts everything to bullet points, causing financial comparisons to lose tabular clarity and news summaries to lose narrative flow. What change would most improve briefing quality?

> Một người dùng đang mở rộng hệ thống nghiên cứu vượt ra ngoài agent tìm kiếm web duy nhất bằng cách thêm các nguồn dữ liệu chuyên biệt. Họ thêm một agent API tài chính trả về JSON có cấu trúc với doanh thu, biên lợi nhuận và tốc độ tăng trưởng; một agent giám sát tin tức trả về các bản tóm tắt dạng văn xuôi về các diễn biến gần đây; và một agent phân tích bằng sáng chế trả về các danh sách có cấu trúc về các lĩnh vực công nghệ. Agent tổng hợp kết hợp chúng thành các bản tóm tắt điều hành (executive briefing). Hiện tại, nó chuyển mọi thứ thành gạch đầu dòng, khiến các so sánh tài chính mất đi sự rõ ràng dạng bảng và các bản tóm tắt tin tức mất đi mạch kể. Thay đổi nào sẽ cải thiện chất lượng briefing nhiều nhất?

- A. Standardize all subagent outputs to prose summaries with inline citations.
- B. Add a format conversion layer between subagents and synthesis that transforms all outputs to a common intermediate representation.
- **C. Update the synthesis agent to render each content type appropriately–financial data as tables, news as prose.** ✅
- D. Standardize all subagent outputs to JSON with fields for claim, evidence, source, and confidence.

**Đáp án đúng: C**

_Mẹo: Thấy tổng hợp nhiều loại nội dung bị ép chung một format → render theo từng loại nội dung (số liệu dạng bảng, tin tức dạng văn xuôi); lỗi nằm ở bước trình bày của synthesis._

## Câu 38 (ID t1q38) - _Chọn 1_

The web search agent has gathered several relevant sources for a research topic. The document analysis agent now needs to examine these sources. How does information typically flow between these two specialized subagents?

> Agent tìm kiếm web đã thu thập một số nguồn liên quan cho một chủ đề nghiên cứu. Giờ đây agent phân tích tài liệu cần xem xét các nguồn này. Thông tin thường được truyền giữa hai subagent chuyên biệt này như thế nào?

- **A. The coordinator agent receives the web search agent's output and includes relevant findings in the prompt when invoking the document analysis agent.** ✅
- B. Both agents access a shared memory store where the web search agent writes findings and the document analysis agent reads them.
- C. The web search agent directly invokes the document analysis agent, passing the discovered sources as parameters.
- D. The agents communicate through an event-driven message queue, with the document analysis agent subscribing to web search completion events.

**Đáp án đúng: A**

_Mẹo: Thấy hỏi thông tin chảy giữa các subagent → luôn qua coordinator: nhận output rồi đưa phần liên quan vào prompt của subagent kế tiếp; subagent không giao tiếp trực tiếp._

## Câu 39 (ID t1q39) - _Chọn 1_

After the web search agent and document analysis agent complete their tasks, the coordinator invokes the synthesis agent. However, the synthesis agent responds that it cannot complete the task because no research findings were provided. What is the most likely cause of this issue?

> Sau khi agent tìm kiếm web và agent phân tích tài liệu hoàn thành nhiệm vụ, coordinator gọi agent tổng hợp. Tuy nhiên, agent tổng hợp phản hồi rằng nó không thể hoàn thành nhiệm vụ vì không có phát hiện nghiên cứu nào được cung cấp. Nguyên nhân nhiều khả năng nhất của vấn đề này là gì?

- A. The synthesis agent needs tools that can fetch results directly from the other agents' conversation histories.
- B. The subagents need to share a single API connection to enable automatic context sharing between invocations.
- **C. The coordinator did not include the outputs from the previous agents in the synthesis agent's prompt.** ✅
- D. The synthesis agent's context window is not large enough to hold the combined outputs from both previous agents.

**Đáp án đúng: C**

_Mẹo: Thấy subagent báo không có dữ liệu đầu vào → nghi coordinator chưa truyền output trước vào prompt; subagent không tự kế thừa context, mọi thứ cần phải truyền tường minh._

## Câu 40 (ID t1q40) - _Chọn 1_

In production, final reports frequently contain claims without proper source attribution. Investigation shows that while the web search and document analysis agents correctly attach citations to their outputs, the synthesis agent loses track of which sources support which conclusions when combining findings. What's the most effective architectural change?

> Trên production, các báo cáo cuối cùng thường chứa những nhận định không có trích dẫn nguồn phù hợp. Điều tra cho thấy rằng trong khi agent tìm kiếm web và agent phân tích tài liệu gắn trích dẫn đúng vào đầu ra của chúng, agent tổng hợp lại không theo dõi được nguồn nào hỗ trợ kết luận nào khi kết hợp các phát hiện. Thay đổi kiến trúc nào hiệu quả nhất?

- **A. Require all subagents to output structured claim-source mappings that the synthesis agent must preserve and merge when combining findings from multiple sources.** ✅
- B. Add a verification step where the report generator uses semantic similarity matching against original sources to reconstruct which claims came from which documents.
- C. Have the coordinator inject source identifier prefixes into text before each handoff, then parse these prefixes at report generation to reconstruct citations.
- D. Maintain complete transcripts of all subagent interactions and add a citation-resolution agent to analyze logs and determine attributions before report generation.

**Đáp án đúng: A**

_Mẹo: Thấy citation mất ở bước tổng hợp → bắt buộc subagent xuất structured claim-source mapping và synthesis phải giữ/gộp; sửa tại nơi mất provenance, không hậu kiểm._

## Câu 41 (ID t1q41) - _Chọn 1_

Production monitoring shows that follow-up queries like "summarize what we learned about market trends" consistently take 40+ seconds. Investigation reveals the coordinator spawns the synthesis subagent for each summarization request, passing 80K+ tokens of accumulated findings. The coordinator already has these findings in its context from orchestrating the research. What's the most effective way to improve response time for these follow-up summaries?

> Giám sát production cho thấy các truy vấn tiếp theo như "summarize what we learned about market trends" luôn mất hơn 40 giây. Điều tra cho thấy coordinator tạo (spawn) subagent tổng hợp cho mỗi yêu cầu tóm tắt, truyền vào hơn 80K token các phát hiện đã tích lũy. Coordinator vốn đã có các phát hiện này trong ngữ cảnh của nó từ việc điều phối nghiên cứu. Cách hiệu quả nhất để cải thiện thời gian phản hồi cho các bản tóm tắt tiếp theo này là gì?

- A. Spawn the synthesis subagent with reduced context and have it request specific findings from the coordinator on-demand.
- B. Pre-generate and cache summaries at multiple granularities whenever new findings accumulate.
- **C. Have the coordinator handle straightforward summarization requests directly using its existing context, reserving subagent spawning for complex analysis.** ✅
- D. Enable prompt caching on the synthesis subagent to reduce the overhead of repeatedly transferring the same research findings.

**Đáp án đúng: C**

_Mẹo: Thấy coordinator đã có sẵn dữ liệu trong context mà vẫn spawn subagent chậm → tự xử lý tác vụ đơn giản trực tiếp, chỉ spawn subagent cho phân tích phức tạp._

## Câu 42 (ID t1q42) - _Chọn 1_

After the web search agent finds 25 sources (120K tokens of raw content), the document analysis agent extracts key insights (15K tokens), and the synthesis agent produces a coherent narrative draft (3K tokens), the coordinator must pass context to the report generation agent for the final output with proper source citations. What context-passing strategy provides the best balance of completeness and efficiency?

> Sau khi agent tìm kiếm web tìm được 25 nguồn (120K token nội dung thô), agent phân tích tài liệu trích xuất các insight chính (15K token), và agent tổng hợp tạo ra một bản nháp tường thuật mạch lạc (3K token), coordinator phải truyền ngữ cảnh cho agent tạo báo cáo để tạo đầu ra cuối cùng với trích dẫn nguồn phù hợp. Chiến lược truyền ngữ cảnh nào cân bằng tốt nhất giữa tính đầy đủ và hiệu quả?

- A. Pass the full accumulated context from all prior agents.
- **B. Pass the synthesis draft along with a structured source index that maps key claims to their source URLs and relevant excerpts.** ✅
- C. Pass a condensed summary of all prior stages that preserves the main findings and attributes them to sources by name only.
- D. Pass only the synthesis draft and have a separate post-processing pipeline match claims to sources and insert citations after the report is generated.

**Đáp án đúng: B**

_Mẹo: Thấy phải chuyển context lớn cho bước cuối cần citation → truyền bản draft gọn kèm source index có cấu trúc (claim → URL/đoạn trích); không truyền toàn bộ raw content hay chỉ draft._

## Câu 43 (ID t1q43) - _Chọn 1_

When analyzing complex legal cases that cite multiple precedents, the document analysis subagent processes each sequentially. A landmark case citing 12 precedents takes over 3 minutes to analyze completely. What's the most effective way to reduce this latency while preserving the coordinator's ability to monitor and debug the system?

> Khi phân tích các vụ án pháp lý phức tạp trích dẫn nhiều tiền lệ, subagent phân tích tài liệu xử lý từng cái một cách tuần tự. Một vụ án mang tính bước ngoặt trích dẫn 12 tiền lệ mất hơn 3 phút để phân tích hoàn chỉnh. Cách hiệu quả nhất để giảm độ trễ này mà vẫn giữ được khả năng giám sát và gỡ lỗi hệ thống của coordinator là gì?

- A. Implement a message queue where precedent analysis tasks are processed asynchronously by a pool of worker agents.
- B. Create a recursive agent hierarchy where analysis agents subdivide work among child agents until reaching single-precedent granularity.
- **C. Have the coordinator spawn parallel document analysis subagents, each handling a subset of precedents, then aggregate results before synthesis.** ✅
- D. Enable the document analysis subagent to spawn its own specialized subagents dynamically when it encounters cases with many citations.

**Đáp án đúng: C**

_Mẹo: Thấy các phần việc độc lập làm chậm khi xử lý tuần tự → coordinator spawn subagent song song theo nhóm rồi tổng hợp; vẫn giữ khả năng giám sát và debug qua coordinator._

## Câu 44 (ID t1q44) - _Chọn 1_

In production, you're distributing complex queries to specialized subagents. The query distribution is uneven and evolving as users discover new applications. What's the most effective approach to optimize for query complexity?

> Trên production, bạn đang phân phối các truy vấn phức tạp cho các subagent chuyên biệt. Sự phân bố truy vấn không đồng đều và liên tục thay đổi khi người dùng khám phá ra các ứng dụng mới. Cách tiếp cận nào hiệu quả nhất để tối ưu theo độ phức tạp của truy vấn?

- **A. Have the coordinator analyze each query dynamically and selectively route subagents based on the query's complexity and routing characteristics.** ✅
- B. Create a fast-track path for factual questions that bypasses subagents entirely, routing only analytical queries through the complete pipeline.
- C. Train a query complexity classifier based on labeled historical data to predict optimal subagent combination.
- D. Implement pattern-based routing that categorizes queries based on factual vs analytical patterns and maps each to a predefined subagent combination.

**Đáp án đúng: A**

_Mẹo: Thấy phân bố truy vấn không đều và thay đổi → để coordinator phân tích từng truy vấn và chọn subagent động; loại routing cứng cố định hoặc luôn chạy full pipeline._

## Câu 45 (ID t1q45) - _Chọn 1_

The synthesis agent receives summarized findings from the web search and document analysis agents, then passes a consolidated summary to the report generator. During testing, you discover the generated reports make factual claims without proper citations–the report generator cannot attribute statements to their original sources because that metadata was lost during the summarization steps. What's the most effective approach to ensure proper source attribution in the final reports?

> Agent tổng hợp nhận các phát hiện đã được tóm tắt từ agent tìm kiếm web và agent phân tích tài liệu, sau đó truyền một bản tóm tắt hợp nhất cho agent tạo báo cáo. Trong quá trình kiểm thử, bạn phát hiện các báo cáo được tạo ra đưa ra các nhận định thực tế mà không có trích dẫn phù hợp – agent tạo báo cáo không thể gán các phát biểu cho nguồn gốc ban đầu vì siêu dữ liệu đó đã bị mất trong các bước tóm tắt. Cách tiếp cận hiệu quả nhất để đảm bảo ghi nhận nguồn đúng trong các báo cáo cuối cùng là gì?

- A. Have the report generator query the web search agent to re-locate sources for claims in the final report.
- B. Instruct the synthesis agent to embed source references inline within its summary text using a consistent citation format.
- **C. Have each agent output structured data separating content summaries from source metadata (URLs, document names, page numbers).** ✅
- D. Skip summarization and pass full raw outputs from web search and document analysis directly to the report generator.

**Đáp án đúng: C**

_Mẹo: Thấy metadata nguồn mất qua các bước tóm tắt → mỗi agent xuất dữ liệu có cấu trúc tách nội dung và source metadata (URL, tên tài liệu, trang) để giữ attribution._

## Câu 46 (ID t1q46) - _Chọn 1_

When implementing your lookup_order MCP tool, the backend sometimes returns errors (e.g., "Order not found" or temporary database failures). What is the correct pattern for communicating these errors back to the agent?

> Khi triển khai công cụ MCP lookup_order của bạn, backend đôi khi trả về lỗi (ví dụ: "Order not found" hoặc lỗi cơ sở dữ liệu tạm thời). Mẫu (pattern) đúng để truyền đạt các lỗi này trở lại agent là gì?

- **A. Return the error message in the tool result content with the isError flag set to true** ✅
- B. Return a success response with a "status" field indicating the error type
- C. Log the error server-side and return an empty result to avoid confusing the model
- D. Throw an exception from the tool handler so the agent framework can catch and log it

**Đáp án đúng: A**

_Mẹo: Thấy đề hỏi cách báo lỗi từ MCP tool về agent → trả thông báo lỗi trong nội dung kết quả kèm isError=true; không ném exception làm hỏng vòng lặp._

## Câu 47 (ID t1q47) - _Chọn 1_

After investigating a billing dispute over 25+ turns, you've identified that duplicate charges occurred due to a payment gateway timeout triggering retry logic. The required refund ($847) exceeds your $500 authorization limit. You need to call escalate_to_human, and the human agent won't have access to your conversation transcript. What context should you pass to enable effective resolution?

> Sau khi điều tra một tranh chấp thanh toán qua hơn 25 lượt, bạn đã xác định rằng các khoản tính phí trùng lặp xảy ra do timeout của cổng thanh toán kích hoạt logic thử lại (retry). Khoản hoàn tiền cần thiết ($847) vượt quá hạn mức ủy quyền $500 của bạn. Bạn cần gọi escalate_to_human, và nhân viên con người sẽ không có quyền truy cập vào bản ghi hội thoại của bạn. Bạn nên truyền ngữ cảnh nào để giải quyết hiệu quả?

- A. The customer's original complaint verbatim plus the tool result excerpts showing duplicate transactions.
- B. The complete conversation transcript with all tool results.
- C. Your diagnosis and the refund amount only.
- **D. A structured summary: customer ID, root cause, refund amount, and recommended action.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy escalate cho người không có transcript → truyền structured summary đủ để hành động ngay (customer ID, root cause, số tiền, đề xuất); không dump cả transcript hay chỉ nói chung chung._

## Câu 48 (ID t1q48) - _Chọn 1_

Your agent has called lookup_order multiple times while investigating a customer's return requests. Each response includes 40+ fields (items, shipping details, payment info, status history). Tool outputs now represent the majority of the conversation's context. The customer mentions two more orders they want to discuss. What's the most effective approach before making additional lookups?

> Agent của bạn đã gọi lookup_order nhiều lần khi điều tra các yêu cầu trả hàng của một khách hàng. Mỗi phản hồi gồm hơn 40 trường (mặt hàng, chi tiết vận chuyển, thông tin thanh toán, lịch sử trạng thái). Đầu ra của công cụ hiện chiếm phần lớn ngữ cảnh của cuộc hội thoại. Khách hàng đề cập thêm hai đơn hàng nữa mà họ muốn thảo luận. Cách tiếp cận hiệu quả nhất trước khi thực hiện thêm các lượt tra cứu là gì?

- A. Proceed with additional lookups without modifying the existing tool output context
- B. Move all tool responses to a vector database with semantic indexing, retrieving relevant portions as the conversation continues
- C. Have the model generate a natural language summary of each order's key details, replacing structured responses with prose descriptions
- **D. Extract only return-relevant fields (items, purchase date, return window, status) from each existing order response, removing verbose details** ✅

**Đáp án đúng: D**

_Mẹo: Thấy tool output dài chiếm context trước khi gọi thêm → trích giữ các field liên quan tác vụ và bỏ chi tiết dài dòng; không giữ nguyên hay xóa sạch kết quả cũ._

## Câu 49 (ID t1q49) - _Chọn 1_

A customer sends: "This is frustrating. I've explained my issue twice and nothing is being resolved. I want to talk to a real person NOW." The agent has not yet called any tools to investigate their account. What should the agent do?

> Một khách hàng gửi: "This is frustrating. I've explained my issue twice and nothing is being resolved. I want to talk to a real person NOW." Agent chưa gọi bất kỳ công cụ nào để điều tra tài khoản của họ. Agent nên làm gì?

- **A. Immediately call escalate_to_human with the conversation history.** ✅
- B. Briefly explain what the agent can help with and offer to resolve the issue quickly, escalating only if the customer repeats their request.
- C. Acknowledge the frustration and ask one targeted question to understand the specific issue before escalating.
- D. First call get_customer and lookup_order to gather account context, then escalate to a human agent.

**Đáp án đúng: A**

_Mẹo: Thấy khách yêu cầu rõ ràng gặp người thật → escalate ngay kèm ngữ cảnh, không cố điều tra hay thuyết phục thử giải quyết trước._

## Câu 50 (ID t1q50) - _Chọn 1_

You're implementing the escalation logic for when the agent should call escalate_to_human. Your team proposes four different approaches for triggering escalation. Which approach will most reliably identify cases that genuinely require human intervention?

> Bạn đang triển khai logic escalation cho việc khi nào agent nên gọi escalate_to_human. Nhóm của bạn đề xuất bốn cách tiếp cận khác nhau để kích hoạt escalation. Cách tiếp cận nào sẽ xác định đáng tin cậy nhất những trường hợp thực sự cần sự can thiệp của con người?

- **A. Instruct the agent to escalate when the customer requests a human, when the issue requires policy exceptions, or when the agent cannot make meaningful progress.** ✅
- B. Configure the agent to escalate after three consecutive tool calls that fail to resolve the customer's stated issue, ensuring a reasonable attempt before involving a human.
- C. Build a rules engine that maps specific issue types, customer segments, and product categories to escalation decisions, removing the need for model judgment calls.
- D. Implement sentiment analysis that monitors for frustration indicators (negative language, repeated questions, exclamation marks) and trigger escalation when the frustration score exceeds a configured threshold.

**Đáp án đúng: A**

_Mẹo: Thấy hỏi tiêu chí kích hoạt escalation → chọn điều kiện rõ ràng: khách yêu cầu người, cần ngoại lệ chính sách, hoặc không tiến triển; loại tiêu chí dựa cảm xúc hay điểm tự tin không đáng tin._

## Câu 51 (ID t1q51) - _Chọn 1_

Your agent is handling a billing dispute. After calling get_customer and lookup_order, it identifies that the dispute involves a promotional pricing error requiring manager approval–beyond the agent's authorization level. How should the workflow handle this mid-process escalation?

> Agent của bạn đang xử lý một tranh chấp thanh toán. Sau khi gọi get_customer và lookup_order, nó xác định rằng tranh chấp liên quan đến một lỗi giá khuyến mãi cần quản lý phê duyệt – vượt quá cấp ủy quyền của agent. Quy trình nên xử lý escalation giữa chừng này như thế nào?

- A. Attempt the refund with process_refund anyway, escalating only if the system rejects the transaction.
- **B. Compile a structured handoff with customer details, order info, and the identified issue before calling escalate_to_human.** ✅
- C. Call escalate_to_human passing only the customer's original message.
- D. Persist the complete conversation and tool response history to a database, then call escalate_to_human with a reference ID.

**Đáp án đúng: B**

_Mẹo: Thấy escalate giữa quy trình do vượt thẩm quyền → lập structured handoff (khách, đơn hàng, vấn đề đã xác định) trước khi gọi escalate_to_human để người nhận không phải làm lại._

## Câu 52 (ID t1q52) - _Chọn 1_

During a billing dispute resolution, your agent successfully retrieves customer info via get_customer and order details via lookup_order, but when attempting to process the refund via process_refund, the tool returns a timeout error. The agent has enough information to explain the billing, confirm the refund eligibility, and verify refund eligibility, but cannot actually process the refund due to the backend failure. What approach best balances first-contact resolution with appropriate error handling?

> Trong quá trình giải quyết một tranh chấp thanh toán, agent của bạn truy xuất thành công thông tin khách hàng qua get_customer và chi tiết đơn hàng qua lookup_order, nhưng khi cố xử lý hoàn tiền qua process_refund, công cụ trả về lỗi timeout. Agent có đủ thông tin để giải thích việc thanh toán, xác nhận điều kiện hoàn tiền và xác minh điều kiện hoàn tiền, nhưng không thể thực sự xử lý hoàn tiền do lỗi backend. Cách tiếp cận nào cân bằng tốt nhất giữa việc giải quyết ngay lần liên hệ đầu tiên và xử lý lỗi phù hợp?

- A. Escalate immediately to a human agent since the refund action cannot be completed
- B. Implement automatic retries with exponential backoff for process_refund, keeping the conversation open until the refund is successfully processed
- C. Confirm the refund will be processed and close the conversation, since the system has all necessary information to complete it automatically
- **D. Explain the billing, confirm refund eligibility, acknowledge the system issue preventing immediate processing, and offer escalation or retry later** ✅

**Đáp án đúng: D**

_Mẹo: Thấy một bước backend thất bại nhưng phần còn lại làm được → cung cấp giá trị đã có, nói rõ sự cố, đề nghị escalate hoặc thử lại sau; không im lặng và không bịa là đã xong._

## Câu 53 (ID t1q53) - _Chọn 1_

Production logs reveal inconsistent error responses when lookup_order fails. The agent sometimes retries (wasting 3-4 turns) before concluding on the error. Your MCP tool currently returns only a plain text error message to Claude. What's the most effective improvement?

> Log production cho thấy các phản hồi lỗi không nhất quán khi lookup_order thất bại. Agent đôi khi thử lại (lãng phí 3-4 lượt) trước khi kết luận về lỗi. Công cụ MCP của bạn hiện chỉ trả về một thông báo lỗi dạng văn bản thuần cho Claude. Cải tiến nào hiệu quả nhất?

- A. Implement retry logic with exponential backoff in your MCP server for all errors, returning only successful results to the agent.
- B. Create an analyze_error MCP tool the agent calls to determine the error type before deciding how to handle it.
- **C. Return structured error responses with retryable: false for business errors and a customer-friendly explanation for Claude to use.** ✅
- D. Add few-shot examples to the system prompt showing how to distinguish retryable from non-retryable errors by parsing error message text.

**Đáp án đúng: C**

_Mẹo: Thấy agent retry vô ích vì lỗi chỉ là text thuần → trả structured error có retryable (false cho lỗi nghiệp vụ) và giải thích thân thiện để agent biết nên retry hay dừng._

## Câu 54 (ID t1q54) - _Chọn 1_

When the agent calls lookup_order and receives order details showing the item was purchased 45 days ago, how does the agentic loop determine whether to call process_refund or escalate_to_human next?

> Khi agent gọi lookup_order và nhận chi tiết đơn hàng cho thấy mặt hàng được mua cách đây 45 ngày, vòng lặp agentic (agentic loop) xác định như thế nào việc tiếp theo nên gọi process_refund hay escalate_to_human?

- A. The agent executes the remaining steps in a tool sequence planned at the start of the request.
- B. The agent follows a pre-configured decision tree mapping order attributes to specific tool calls.
- **C. The order details are added to the conversation and the model reasons about which action to take.** ✅
- D. The orchestration layer automatically routes to the next tool based on the order's status field.

**Đáp án đúng: C**

_Mẹo: Thấy hỏi agentic loop chọn bước tiếp theo → kết quả tool được thêm vào conversation và model tự suy luận hành động tiếp; không có bộ định tuyến cứng ngoài model._

## Câu 55 (ID t1q55) - _Chọn 1_

A customer writes: "I've been going back and forth on this return for days. I just want to speak to someone who can actually help me." The agent has confirmed via lookup_order that the return is straightforward–within policy and eligible for immediate processing. What should the agent do?

> Một khách hàng viết: "I've been going back and forth on this return for days. I just want to speak to someone who can actually help me." Agent đã xác nhận qua lookup_order rằng việc trả hàng này rất đơn giản–nằm trong chính sách và đủ điều kiện để xử lý ngay lập tức. Agent nên làm gì?

- A. Process the refund via process_refund to resolve the underlying issue, then inform them it's complete
- B. Ask what specifically hasn't worked in previous attempts before deciding whether to escalate or resolve automatically
- **C. Acknowledge frustration, inform them this is resolvable now, and offer to complete it or escalate** ✅
- D. Call escalate_to_human immediately to honor the customer's request

**Đáp án đúng: C**

_Mẹo: Thấy khách bực nhưng việc giải quyết được ngay → ghi nhận cảm xúc, nói rõ có thể xử lý ngay, rồi đề nghị hoàn tất hoặc escalate; để khách chọn, không tự động escalate._

## Câu 56 (ID t1q56) - _Chọn 1_

Compliance requires that refunds exceeding $500 must automatically escalate to a human agent–this rule cannot be left to model discretion. Despite clear system prompt instructions, production logs show the agent occasionally processes high-value refunds directly (3% failure rate). How should you achieve guaranteed compliance?

> Quy định tuân thủ (compliance) yêu cầu các khoản hoàn tiền vượt quá $500 phải tự động được escalate đến nhân viên con người–quy tắc này không thể để tùy theo quyết định của model. Mặc dù system prompt có hướng dẫn rõ ràng, log production cho thấy agent đôi khi vẫn xử lý trực tiếp các khoản hoàn tiền giá trị cao (tỷ lệ lỗi 3%). Bạn nên làm thế nào để đảm bảo tuân thủ một cách chắc chắn?

- **A. Implement a hook to intercept tool calls; when the refund process amount exceeds $500, block it and invoke human escalation.** ✅
- B. Strengthen the system prompt with emphatic language: "CRITICAL POLICY: Refunds over $500 MUST trigger human escalation. NEVER process these directly."
- C. Modify the refund tool to return an error with message "Amount exceeds policy limit–please escalate" when threshold is exceeded.
- D. Add few-shot examples to the prompt showing correct escalation behavior at various refund amounts ($400, $500, $600).

**Đáp án đúng: A**

_Mẹo: Thấy quy tắc tuân thủ tuyệt đối mà prompt vẫn lỗi vài % → chọn hook chặn tool call vượt ngưỡng và chuyển escalation (deterministic); loại phương án chỉ sửa prompt._

## Câu 57 (ID t1q57) - _Chọn 1_

A customer raises three separate issues during one session: a refund inquiry (turns 1-15), a subscription question (turns 16-30), and a payment method update (turns 31-45). At turn 48, the customer asks "What happened with my refund?" The conversation is approaching context limits. What strategy best maintains the agent's ability to address all issues throughout the session?

> Một khách hàng nêu ba vấn đề riêng biệt trong một phiên: một yêu cầu về hoàn tiền (lượt 1-15), một câu hỏi về gói đăng ký (lượt 16-30), và việc cập nhật phương thức thanh toán (lượt 31-45). Ở lượt 48, khách hàng hỏi "What happened with my refund?" Cuộc hội thoại đang gần chạm giới hạn context. Chiến lược nào duy trì tốt nhất khả năng của agent trong việc xử lý tất cả các vấn đề xuyên suốt phiên?

- **A. Extract and persist structured issue data (order IDs, amounts, statuses) into a separate context layer.** ✅
- B. Rely on MCP tools to re-fetch relevant information on demand when the customer references earlier issues.
- C. Implement sliding window context that retains the most recent 30 turns.
- D. Summarize earlier turns into a narrative description, preserving full message history only for the active issue.

**Đáp án đúng: A**

_Mẹo: Thấy hội thoại dài nhiều chủ đề gần giới hạn context → trích và lưu dữ liệu có cấu trúc (ID, số tiền, trạng thái) vào lớp riêng; không giữ nguyên transcript hay tóm tắt chung chung._

## Câu 58 (ID t1q58) - _Chọn 1_

The agent verifies customer identity through a multi-step process before resetting passwords. During testing, you notice that after the customer answers the third verification question, the agent asks them to provide their name again, as if the earlier exchange never happened. What's the most likely cause of this behavior?

> Agent xác minh danh tính khách hàng qua một quy trình nhiều bước trước khi đặt lại mật khẩu. Trong quá trình kiểm thử, bạn nhận thấy rằng sau khi khách hàng trả lời câu hỏi xác minh thứ ba, agent lại yêu cầu họ cung cấp tên một lần nữa, như thể những trao đổi trước đó chưa từng xảy ra. Nguyên nhân có khả năng nhất của hành vi này là gì?

- A. The prompt lacks instructions telling Claude to remember information across multiple exchanges.
- B. The verification tool is clearing the agent's internal state after each successful validation step.
- C. Claude's memory retention is limited to two conversational turns by default, requiring explicit configuration to extend it.
- **D. The conversation history isn't being passed in subsequent API requests.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy agent 'quên' điều vừa nói giữa các lượt → nghi lịch sử chưa được gửi lại; API stateless, Claude không có bộ nhớ giữa các call nên phải truyền cả messages mỗi request._

## Câu 59 (ID t1q59) - _Chọn 1_

Your process_refund tool returns two types of errors: technical errors ("503 Service Unavailable", "Connection timeout") that are transient (5% of calls), and business errors ("Order exceeds 30-day return window", "Item already refunded") that are permanent (12% of calls). Monitoring shows the agent wastes 3-4 turns retrying business errors that can never succeed. Currently, both error types return only a plain text message to Claude. What's the most effective way to reduce wasted retries while improving customer-facing response quality?

> Tool process_refund của bạn trả về hai loại lỗi: lỗi kỹ thuật ("503 Service Unavailable", "Connection timeout") mang tính tạm thời (5% số lần gọi), và lỗi nghiệp vụ ("Order exceeds 30-day return window", "Item already refunded") mang tính vĩnh viễn (12% số lần gọi). Việc giám sát cho thấy agent lãng phí 3-4 lượt để thử lại các lỗi nghiệp vụ vốn không bao giờ có thể thành công. Hiện tại, cả hai loại lỗi chỉ trả về một thông báo văn bản thuần cho Claude. Cách hiệu quả nhất để giảm các lần thử lại lãng phí đồng thời cải thiện chất lượng phản hồi hướng đến khách hàng là gì?

- A. Add few-shot examples showing how to distinguish retryable from non-retryable errors by parsing error message text.
- **B. Return structured error responses with retryable: false for business errors and a customer-friendly explanation for Claude to use.** ✅
- C. Implement automatic retry logic at the tool level for technical errors only, passing business errors to Claude without retries.
- D. Add a check_refund_eligibility tool that must be called before process_refund to prevent business rule violations.

**Đáp án đúng: B**

_Mẹo: Thấy agent retry lỗi nghiệp vụ vĩnh viễn → structured error với retryable: false cho lỗi nghiệp vụ kèm giải thích thân thiện; phân biệt lỗi tạm thời và lỗi vĩnh viễn trong tool result._

## Câu 60 (ID t1q60) - _Chọn 1_

A customer returns 4 hours after their initial session about the same billing dispute. The previous 32-turn session contains context: lookup_status_result messages containing "Status: Pending Refund" and significant tokens from prior lookup results. The agent needs to be prepared to answer the customer fully. What approach most reliably handles returning customers?

> Một khách hàng quay lại sau 4 giờ kể từ phiên ban đầu về cùng một tranh chấp thanh toán. Phiên 32 lượt trước đó chứa context: các message lookup_status_result có chứa "Status: Pending Refund" và một lượng token đáng kể từ các kết quả tra cứu trước. Agent cần sẵn sàng để trả lời khách hàng một cách đầy đủ. Cách tiếp cận nào xử lý đáng tin cậy nhất đối với khách hàng quay lại?

- **A. Start a new session, inject a structured summary of the previous interaction (issue type, resolution steps, current status), then make fresh tool calls as needed.** ✅
- B. Resume with the full conversation and add a system prompt instruction that instructs the agent to prioritize resolving the pending refund.
- C. Resume with state and configure the agent to automatically re-call all previous tool_results messages to ensure data freshness.
- D. Resume the previous session with the full history and ask the customer to restate the dispute before deciding whether fresh lookups are necessary.

**Đáp án đúng: A**

_Mẹo: Thấy khách quay lại sau khoảng gián đoạn, dữ liệu cũ có thể đã đổi → session mới, inject structured summary rồi gọi tool lấy dữ liệu mới; không nạp lại nguyên session cũ._

## Câu 61 (ID t1q61) - _Chọn 1_

Your extraction pipeline processes invoices and extracts line items, subtotals, tax amounts, and grand totals. During evaluation, you discover that in 18% of extractions, the sum of extracted line item amounts doesn't match the extracted grand total—sometimes due to OCR errors in the source document, sometimes due to extraction mistakes by the model. Downstream accounting systems reject records with mismatched totals. What's the most effective approach to improve extraction reliability?

> Pipeline trích xuất của bạn xử lý hóa đơn và trích xuất các mục hàng (line items), tổng phụ, số tiền thuế và tổng cộng. Trong quá trình đánh giá, bạn phát hiện rằng ở 18% số lần trích xuất, tổng các số tiền mục hàng được trích xuất không khớp với tổng cộng được trích xuất—đôi khi do lỗi OCR trong tài liệu nguồn, đôi khi do lỗi trích xuất của model. Các hệ thống kế toán phía sau từ chối các bản ghi có tổng không khớp. Cách tiếp cận hiệu quả nhất để cải thiện độ tin cậy của việc trích xuất là gì?

- A. Add few-shot examples demonstrating invoices where extracted line items sum correctly to the stated total, encouraging the model to produce mathematically consistent extractions.
- B. Implement post-processing that automatically adjusts line item amounts proportionally when their sum doesn't match the stated total.
- C. Extract line items and totals independently, then use a separate validation model to reconcile discrepancies by determining which extracted values are most likely correct.
- **D. Add a "calculated_total" field where the model sums extracted line items alongside a "stated_total" field. Flag records for human review when values differ.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy số liệu thành phần không khớp tổng → lưu cả giá trị tự tính và giá trị nêu trên tài liệu rồi flag review khi lệch; biến mâu thuẫn thành tín hiệu kiểm tra._

## Câu 62 (ID t1q62) - _Chọn 1_

An engineer asks your agent to identify untested code paths in a legacy payment processing module spanning 45 files. After reading the first 8 source files, the agent's responses are becoming noticeably less accurate — it's forgetting previously discussed code patterns and hasn't yet located all test files or traced critical payment flows. What's the most effective approach to complete this investigation?

> Một kỹ sư yêu cầu agent của bạn xác định các đường dẫn code chưa được kiểm thử trong một module xử lý thanh toán cũ (legacy) gồm 45 file. Sau khi đọc 8 file nguồn đầu tiên, các phản hồi của agent trở nên kém chính xác rõ rệt — nó quên các mẫu code đã thảo luận trước đó và vẫn chưa xác định được tất cả các file test hay lần theo các luồng thanh toán quan trọng. Cách tiếp cận hiệu quả nhất để hoàn tất cuộc điều tra này là gì?

- A. Clear context with /clear, then selectively re-read only the most critical files discovered so far, writing key findings to a scratchpad file that persists between context resets.
- **B. Spawn subagents to investigate specific questions (e.g., "find all test files for payment processing", "trace refund flow dependencies") while the main agent coordinates findings and preserves high-level understanding.** ✅
- C. Document all current findings in a summary report, clear context completely, then use that report as the sole reference for continuing the investigation.
- D. Switch to using Grep to search for specific function names instead of reading full files, reducing the content loaded into context for remaining exploration.

**Đáp án đúng: B**

_Mẹo: Thấy điều tra codebase lớn làm agent suy giảm → giao câu hỏi cụ thể cho subagent, agent chính điều phối và giữ hiểu biết tổng thể; không nhồi tất cả vào một context._

## Câu 63 (ID t1q63) - _Chọn 1_

The coordinator agent has AgentDefinitions configured for all four specialized subagents, each with appropriate descriptions, prompts, and tool restrictions. During testing, you notice the coordinator correctly reasons about when to delegate — it generates messages like "I'll ask the web search agent to find sources on this topic" — but no subagent execution ever occurs. The coordinator then proceeds as if the delegation happened and continues with incomplete information. Logs show no errors. What is the most likely cause?

> Coordinator agent được cấu hình AgentDefinitions cho cả bốn subagent chuyên biệt, mỗi subagent có mô tả, prompt và các hạn chế tool phù hợp. Trong quá trình kiểm thử, bạn nhận thấy coordinator suy luận đúng về thời điểm cần ủy quyền — nó tạo ra các thông điệp như "I'll ask the web search agent to find sources on this topic" — nhưng không có subagent nào thực sự được thực thi. Sau đó coordinator tiếp tục như thể việc ủy quyền đã xảy ra và tiến hành với thông tin chưa đầy đủ. Log không hiển thị lỗi nào. Nguyên nhân có khả năng nhất là gì?

- A. Subagent context isolation means task descriptions from the coordinator don't automatically reach subagents; you need to configure explicit context forwarding in ClaudeAgentOptions.
- B. The AgentDefinitions are configured correctly, but the coordinator's system prompt doesn't explicitly list the available subagent types, preventing the model from knowing they can be invoked.
- C. The coordinator's max_tokens setting is too low, causing the Task tool invocation to be truncated before the subagent type parameter can be specified.
- **D. The coordinator's allowedTools configuration doesn't include "Task", so while it can reason about delegation, it cannot invoke the tool required to spawn subagents.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy coordinator nói sẽ giao việc nhưng không có subagent chạy và không báo lỗi → kiểm tra allowedTools có 'Task'; thiếu thì chỉ suy luận chứ không spawn được._

## Câu 64 (ID t1q64) - _Chọn 1_

In production, you observe that simple fact-checking queries (e.g., "What year was the Paris Climate Agreement signed?") traverse all four subagents sequentially, consuming 40+ seconds and significant tokens per query. Complex comparative research benefits from the full pipeline. Your query distribution is diverse and evolving as users discover new applications. What's the most effective approach to optimize for varying query complexity?

> Trong production, bạn quan sát thấy các truy vấn kiểm chứng sự kiện đơn giản (ví dụ: "What year was the Paris Climate Agreement signed?") đi qua cả bốn subagent tuần tự, tiêu tốn hơn 40 giây và lượng token đáng kể cho mỗi truy vấn. Các nghiên cứu so sánh phức tạp được hưởng lợi từ toàn bộ pipeline. Phân bố truy vấn của bạn rất đa dạng và liên tục thay đổi khi người dùng khám phá ra các ứng dụng mới. Cách tiếp cận hiệu quả nhất để tối ưu cho độ phức tạp truy vấn khác nhau là gì?

- **A. Have the coordinator analyze each query and dynamically decide which subagents to invoke based on its assessment of query requirements.** ✅
- B. Train a query complexity classifier on labeled historical data to predict optimal subagent combinations, retraining periodically as query patterns evolve.
- C. Create a fast-path for factual questions that bypasses subagents entirely, routing all other queries through the complete pipeline to ensure research thoroughness.
- D. Implement pattern-based routing that categorizes queries by structure (single-fact vs. comparative vs. analytical) and maps each category to a predefined subagent combination.

**Đáp án đúng: A**

_Mẹo: Thấy truy vấn đơn giản đi qua full pipeline gây chậm → coordinator đánh giá từng truy vấn và gọi động subagent cần thiết; loại pipeline cố định hoặc phân loại bằng quy tắc cứng._

## Câu 65 (ID t1q65) - _Chọn 1_

Production logs reveal inconsistent error handling: when lookup_order fails, the agent sometimes retries 5+ times (wasteful when the order ID doesn't exist), sometimes escalates immediately (premature for temporary network issues), and sometimes asks users for clarification (inappropriate when the issue is a backend permission error). Investigation shows your MCP tool returns uniform error responses: {"isError": true, "content": [{"type": "text", "text": "Operation failed"}]}. The agent cannot distinguish between error types. What's the most effective improvement?

> Log production cho thấy việc xử lý lỗi không nhất quán: khi lookup_order thất bại, agent đôi khi thử lại 5+ lần (lãng phí khi order ID không tồn tại), đôi khi escalate ngay lập tức (quá sớm đối với sự cố mạng tạm thời), và đôi khi hỏi người dùng để làm rõ (không phù hợp khi vấn đề là lỗi quyền truy cập ở backend). Điều tra cho thấy MCP tool của bạn trả về các phản hồi lỗi đồng nhất: {"isError": true, "content": [{"type": "text", "text": "Operation failed"}]}. Agent không thể phân biệt các loại lỗi. Cải tiến hiệu quả nhất là gì?

- A. Create an analyze_error MCP tool the agent calls after any failure to determine the error category and recommended action.
- **B. Enhance error responses with structured metadata: include errorCategory (transient/validation/permission), isRetryable boolean, and a description of what caused the failure.** ✅
- C. Add few-shot examples to the system prompt demonstrating how to interpret error message patterns and select appropriate responses for each.
- D. Implement retry logic with exponential backoff in your MCP server for all errors, returning to the agent only after retries are exhausted.

**Đáp án đúng: B**

_Mẹo: Thấy agent xử lý lỗi thất thường vì lỗi MCP đồng nhất 'failed' → thêm metadata có cấu trúc: errorCategory, isRetryable, mô tả nguyên nhân để agent chọn retry, hỏi lại hay escalate._

## Câu 66 (ID t1q66) - _Chọn 1_

Users report that final reports sometimes lack depth on specific subtopics. Investigation shows that the document analysis agent frequently identifies gaps—for instance, noting "the retrieved sources discuss API authentication but lack details on token refresh patterns"—but under the current strict pipeline, this insight isn't actionable since search has already completed. What's the most effective architectural change?

> Người dùng báo cáo rằng các báo cáo cuối cùng đôi khi thiếu chiều sâu về các chủ đề con cụ thể. Điều tra cho thấy document analysis agent thường xuyên xác định được các khoảng trống—ví dụ, ghi nhận rằng "the retrieved sources discuss API authentication but lack details on token refresh patterns"—nhưng với pipeline nghiêm ngặt hiện tại, nhận định này không thể hành động được vì việc tìm kiếm đã hoàn tất. Thay đổi kiến trúc hiệu quả nhất là gì?

- A. Have the synthesis agent attach confidence scores to each section and flag areas with insufficient coverage for manual review.
- **B. Have the analysis agent report specific gaps to the coordinator, which triggers targeted searches and re-invokes analysis until sufficient.** ✅
- C. Add a research planning agent before the search phase that decomposes topics into specific sub- questions.
- D. Have the coordinator review analysis output for gap indicators and re-invoke search with gapinformed queries when gaps are detected.

**Đáp án đúng: B**

_Mẹo: Thấy phát hiện thiếu hụt của agent phân tích không dùng được vì pipeline một chiều → cho phép báo gap về coordinator để tìm kiếm bổ sung rồi phân tích lại theo vòng lặp._

## Câu 67 (ID t1q67) - _Chọn 1_

This currently requires manually copy-pasting content into conversations. The team wants the agent to access this standard Jira ticket data directly. What's the most effective approach?

> Hiện tại việc này đòi hỏi phải sao chép-dán thủ công nội dung vào các cuộc hội thoại. Nhóm muốn agent truy cập trực tiếp dữ liệu ticket Jira tiêu chuẩn này. Cách tiếp cận hiệu quả nhất là gì?

- A. Use the Bash tool with curl to call Jira's REST API, including authentication headers and parsing JSON responses inline.
- B. Build a custom MCP server wrapping Jira's API with tools designed specifically for this team's code review workflow.
- **C. Integrate an existing Jira MCP server that exposes tickets, comments, and metadata through discoverable tool interfaces.** ✅
- D. Export Jira tickets to markdown files in the repository that the agent accesses using the Read tool.

**Đáp án đúng: C**

_Mẹo: Thấy cần truy cập dịch vụ bên thứ ba chuẩn (Jira...) → dùng MCP server có sẵn expose dữ liệu qua tool; không tự viết tích hợp từ đầu hay tiếp tục copy-paste._

## Câu 68 (ID t1q68) - _Chọn 1_

A critical bug is affecting production users. Error logs show exceptions in the OrderProcessing module with a clear stack trace pointing to a specific area, but you haven't worked with this module before. What's the most effective approach?

> Một lỗi nghiêm trọng đang ảnh hưởng đến người dùng production. Log lỗi cho thấy các exception trong module OrderProcessing với một stack trace rõ ràng chỉ đến một khu vực cụ thể, nhưng bạn chưa từng làm việc với module này. Cách tiếp cận hiệu quả nhất là gì?

- **A. Use direct execution to examine the stack trace, read the relevant code, and implement a fix once you identify the root cause.** ✅
- B. Use plan mode to analyze the error in context of the module's design, enumerate potential root causes, and prioritize fixes systematically.
- C. Start with direct execution to gather initial information, then switch to plan mode to design a comprehensive solution before implementing.
- D. Enter plan mode to explore the module's architecture and dependencies before attempting any fix.

**Đáp án đúng: A**

_Mẹo: Thấy lỗi production có stack trace rõ, phạm vi hẹp → thực thi trực tiếp: đọc trace, xem code liên quan, sửa khi thấy root cause; không dựng kế hoạch hay subagent thừa._

## Câu 69 (ID t1q69) - _Chọn 1_

After deploying the automated review, you notice high precision but low recall — real bugs are slipping through undetected. Investigation reveals your review prompt instructs Claude to "only report high- confidence issues you are certain about" and "err on the side of not commenting." Developers appreciate the low noise, but a race condition that caused a production outage was visible in a reviewed PR and went unreported. You need to substantially improve bug detection while keeping false positive rates manageable for your team. What is the most effective approach?

> Sau khi triển khai hệ thống review tự động, bạn nhận thấy độ chính xác (precision) cao nhưng độ phủ (recall) thấp — các lỗi thật lọt qua mà không bị phát hiện. Điều tra cho thấy review prompt của bạn hướng dẫn Claude "only report high- confidence issues you are certain about" và "err on the side of not commenting." Các developer đánh giá cao việc ít nhiễu, nhưng một race condition gây ra sự cố ngừng hoạt động production đã hiển thị rõ trong một PR đã được review mà không được báo cáo. Bạn cần cải thiện đáng kể khả năng phát hiện lỗi trong khi giữ tỷ lệ false positive ở mức chấp nhận được cho nhóm của bạn. Cách tiếp cận hiệu quả nhất là gì?

- **A. Split the review into a finding stage where Claude's goal is coverage — flagging every potential issue with confidence and severity metadata — and a separate stage that thresholds those findings.** ✅
- B. Add detailed few-shot examples demonstrating bug categories Claude should flag — race conditions, null dereferences, error handling gaps — while keeping the high-confidence filtering instruction to maintain current precision levels.
- C. Remove the conservative filtering instructions and prompt Claude to report all potential issues, then apply a programmatic filter to deduplicate and suppress categories that historically generate false positives.
- D. Expand the context window by including related test files, recent git history, and the module's dependency graph alongside the diff, giving Claude richer signals to assess issue severity.

**Đáp án đúng: A**

_Mẹo: Thấy precision cao nhưng recall thấp do prompt bảo 'chỉ báo khi chắc chắn' → tách giai đoạn: finding ưu tiên coverage kèm confidence/severity, rồi giai đoạn riêng lọc theo ngưỡng._

## Câu 70 (ID t1q70) - _Chọn 1_

Your remove_team_member tool uses a dry_run: boolean parameter for previewing impacts before execution. Production monitoring shows the agent bypasses the preview step in 15% of calls by calling with dry_run=false directly. You need to ensure every removal is preceded by a preview that the user explicitly confirms. What is the most reliable approach?

> Tool remove_team_member của bạn dùng tham số dry_run: boolean để xem trước các tác động trước khi thực thi. Việc giám sát production cho thấy agent bỏ qua bước xem trước ở 15% số lần gọi bằng cách gọi trực tiếp với dry_run=false. Bạn cần đảm bảo mỗi lần xóa đều được đi trước bởi một bản xem trước mà người dùng xác nhận rõ ràng. Cách tiếp cận đáng tin cậy nhất là gì?

- A. Add detailed instructions and few-shot examples to the tool description requiring the agent to always call with dry_run=true first and wait for user confirmation before calling with dry_run=false.
- B. Annotate the tool as requiring confirmation and configure the orchestration layer to prompt the user for approval before forwarding any calls to annotated tools.
- **C. Replace with two tools: preview_remove_member returns impact details and a single-use confirmation token; execute_remove_member requires that token, binding execution to the specific previewed action.** ✅
- D. Add server-side validation that permits dry_run=false only when a dry_run=true call with identical parameters occurred within the past 60 seconds.

**Đáp án đúng: C**

_Mẹo: Thấy agent bỏ qua bước preview và đề yêu cầu bắt buộc → chọn thiết kế ép thứ tự bằng cấu trúc tool (token dùng một lần ràng buộc execute), không dựa vào cờ boolean hay prompt._

## Câu 71 (ID t1q71) - _Chọn 1_

Your invoice extraction uses tool use with strict JSON schemas. JSON syntax errors never occur, but 12% of extractions fail semantic validation--for example, line Item amounts don't extracted total, or vendor IDs don't match valid formats. These failures currently route to manual review. What's the most effective approach to reduce manual review volume while maintaining accuracy?

> Việc trích xuất hóa đơn của bạn dùng tool use với các JSON schema nghiêm ngặt. Lỗi cú pháp JSON không bao giờ xảy ra, nhưng 12% số lần trích xuất thất bại ở bước kiểm tra ngữ nghĩa--ví dụ, các số tiền line Item không khớp tổng đã trích xuất, hoặc vendor ID không khớp định dạng hợp lệ. Hiện tại các lỗi này được chuyển sang xem xét thủ công. Cách tiếp cận hiệu quả nhất để giảm khối lượng xem xét thủ công mà vẫn duy trì độ chính xác là gì?

- A. Add stricter schema constraints with detailed field descriptions to prevent the model from generating invalid values initially.
- B. Retry the extraction up to 3 times when validation fallis, accepting the first result that passes validation.
- C. Implement post-processing logic that automatically corrects common amors, such as recalculating totais from line items when sums don't match.
- **D. When validation falls, make a follow-up request with the document, extraction, and validation errors for model correction.** ✅

**Đáp án đúng: D**

_Mẹo: JSON syntax đúng nhưng lỗi semantic validation → chọn validation-retry: gửi lại tài liệu, kết quả trích xuất và lỗi cụ thể để model tự sửa; schema strict không bắt được lỗi ngữ nghĩa._

## Câu 72 (ID t1q72) - _Chọn 1_

Your system must extract event details from calendar invitations and output JSON that strictly conforms to a schema with fields for title, date, time, location, and attendees. Downstream reject any malformed or non- conformant JSON. What approach provides the most reliable schema compliance?

> Hệ thống của bạn phải trích xuất chi tiết sự kiện từ các lời mời lịch và xuất ra JSON tuân thủ nghiêm ngặt một schema với các trường title, date, time, location và attendees. Hệ thống phía sau từ chối mọi JSON sai định dạng hoặc không tuân thủ. Cách tiếp cận nào cung cấp sự tuân thủ schema đáng tin cậy nhất?

- A. Include detailed JSON formatting instructions and the target schema in your prompt, then parse Claude's text response as JSON.
- B. Pre-fill Claude's response with an opening brace to force JSON output, then complete and parse the response.
- **C. Define a tool with your target schema as input parameters and have Claude call it with the extracted data.** ✅
- D. Append instructions like "Output only valid JSON matching the schema exactly" and implement retry logic to re-prompt when JSON parsing fails.

**Đáp án đúng: C**

_Mẹo: Thấy đề cần output JSON tuân thủ schema đáng tin cậy nhất → chọn định nghĩa tool với schema làm input và dùng tool_use; loại phương án chỉ yêu cầu 'trả JSON' trong prompt._

## Câu 73 (ID t1q73) - _Chọn 1_

Your extraction system uses tool_use with a JSON schema containing 12 fields and detailed descriptions, totaling approximately 2,500 tokens for the complete tool definition. Processing documents under 150K tokens yields 98% accuracy. For documents between 175-190K tokens, accuracy drops to 71%, with information from the final third consistently missed. The model's context window is 200K tokens. What is the most likely cause?

> Hệ thống trích xuất của bạn dùng tool_use với một JSON schema gồm 12 trường và các mô tả chi tiết, tổng cộng khoảng 2,500 token cho toàn bộ định nghĩa tool. Xử lý các tài liệu dưới 150K token cho độ chính xác 98%. Với các tài liệu từ 175-190K token, độ chính xác giảm xuống 71%, với thông tin ở một phần ba cuối liên tục bị bỏ sót. Context window của model là 200K token. Nguyên nhân có khả năng nhất là gì?

- A. Schemas exceeding 8-10 fields increase decision complexity during parameter generation, reducing extraction accuracy independent of document length.
- B. The model distributes attention proportionally across input length, causing fields mentioned only once near the document's end to receive insufficient processing focus.
- C. Very long documents exceed the model's effective attention span regardless of context limits, causing accuracy degradation for content farther from the prompt instructions.
- **D. Tool definitions consume input context tokens. Combined with system prompts and document content, the total approaches the context limit, degrading end-of-document processing.** ✅

**Đáp án đúng: D**

_Mẹo: Accuracy tụt khi input gần sát context window, phần cuối bị bỏ sót → nghĩ đến tổng token (tool definition + system prompt + tài liệu) áp sát giới hạn, không phải lỗi schema hay model._

## Câu 74 (ID t1q74) - _Chọn 1_

The extraction pipeline receives documents of varying types—some are invoices, others are contracts, and some are receipts. You've defined separate extraction tools, each with its own schema tailored to the document type. During testing, you observe that with tool_choice: "auto", Claude sometimes returns conversational text instead of calling an extraction tool, causing downstream parsing failures. You need guaranteed structured output without knowing the document type in advance. What's the most effective approach?

> Pipeline trích xuất nhận các tài liệu thuộc nhiều loại khác nhau—một số là hóa đơn, số khác là hợp đồng, và một số là biên lai. Bạn đã định nghĩa các tool trích xuất riêng biệt, mỗi tool có schema riêng phù hợp với loại tài liệu. Trong quá trình kiểm thử, bạn quan sát thấy với tool_choice: "auto", Claude đôi khi trả về văn bản hội thoại thay vì gọi một tool trích xuất, gây ra lỗi parse ở phía sau. Bạn cần output có cấu trúc được đảm bảo mà không biết trước loại tài liệu. Cách tiếp cận hiệu quả nhất là gì?

- A. Add a preliminary classification call, then make a second call with tool_choice forced to the identified extraction tool.
- **B. Set tool_choice: "any" with all extraction tools defined.** ✅
- C. Consolidate all document types into a single unified-schema extraction tool and force that tool.
- D. Keep tool_choice: "auto" with system prompt instructions requiring tool use.

**Đáp án đúng: B**

_Mẹo: Cần output có cấu trúc đảm bảo nhưng chưa biết trước loại tài liệu → tool_choice 'any' (buộc gọi một tool, model tự chọn); 'auto' có thể trả text, ép một tool cụ thể cần biết loại trước._

## Câu 75 (ID t1q75) - _Chọn 1_

Monitoring shows 12% of extractions fall Pydantic validation with specific errors like "expected float for quantity, got '2 to 3". Retrying these requests without modification produces failures. What's the most effective approach to recover from these validation failures?

> Việc giám sát cho thấy 12% số lần trích xuất thất bại ở kiểm tra Pydantic với các lỗi cụ thể như "expected float for quantity, got '2 to 3". Thử lại các request này mà không chỉnh sửa vẫn tạo ra lỗi. Cách tiếp cận hiệu quả nhất để khôi phục từ các lỗi kiểm tra này là gì?

- A. Set temperature to 0 to eliminate output variability and ensure consistent formatting
- **B. Send a follow-up request including the validation error, asking the model to correct its output** ✅
- C. Implement a secondary pipeline using a larger model tier to reprocess documents that fail validation
- D. Pre-process source documents to standardize problematic formats before sending them for extraction

**Đáp án đúng: B**

_Mẹo: Retry y nguyên thì vẫn lỗi lặp lại → chọn retry có thông tin: gửi kèm lỗi validation cụ thể để model sửa; retry mù chỉ phí token khi lỗi có tính hệ thống._

## Câu 76 (ID t1q76) - _Chọn 1_

After three months of weekly sessions, your conversation history has grown to 85,000 tokens. When users ask "What did we conclude about the theme of isolation?", the assistant provides generic literary analysis rather than referencing the group's specific insights from earlier sessions. Discussions often build on previous meetings' conclusions, so maintaining narrative context is important. What's the most effective approach?

> Sau ba tháng các phiên hàng tuần, lịch sử hội thoại của bạn đã tăng lên 85,000 token. Khi người dùng hỏi "What did we conclude about the theme of isolation?", trợ lý đưa ra phân tích văn học chung chung thay vì tham chiếu đến những nhận định cụ thể của nhóm từ các phiên trước. Các cuộc thảo luận thường xây dựng trên kết luận của các buổi họp trước, nên việc duy trì context tường thuật là quan trọng. Cách tiếp cận hiệu quả nhất là gì?

- A. Add structured XML tags to mark significant discussion conclusions throughout the conversation history.
- B. Implement rolling window truncation to keep only the most recent 25,000 tokens.
- C. Use semantic embedding to index the full conversation history and retrieve only relevant past exchanges for each user query, replacing the linear conversation format with retrieved segments.
- **D. Implement progressive summarization where older conversation blocks are replaced with concise summaries that explicitly extract key conclusions, decisions, and recurring themes, keeping recent exchanges verbatim.** ✅

**Đáp án đúng: D**

_Mẹo: Hội thoại dài, cần giữ kết luận các phiên trước → progressive summarization: tóm tắt phần cũ có trích rõ kết luận/quyết định, giữ nguyên văn các lượt gần đây; không cắt cụt hay nhồi toàn bộ._

## Câu 77 (ID t1q77) - _Chọn 1_

You're Implementing a feature where users refine their playlist preferences through multiple conversation turns. After deploying, you notice Claude's responses don't reflect what us earlier in the same conversation— for example, a user says they love jazz, but two messages later Claude asks what genres they enjoy. What is the most likely cause?

> Bạn đang triển khai một tính năng trong đó người dùng tinh chỉnh sở thích playlist của họ qua nhiều lượt hội thoại. Sau khi triển khai, bạn nhận thấy các phản hồi của Claude không phản ánh những gì đã nói trước đó trong cùng cuộc hội thoại— ví dụ, một người dùng nói họ yêu thích jazz, nhưng hai tin nhắn sau Claude lại hỏi họ thích thể loại nào. Nguyên nhân có khả năng nhất là gì?

- **A. Your application isn't including prior messages in the messages array** ✅
- B. The model's context window has been exceeded by the conversation length
- C. Claude requires a vector database connection to maintain conversation memory
- D. The Claude API requires a session_id parameter that you haven't configured

**Đáp án đúng: A**

_Mẹo: Claude 'quên' ngay trong cùng cuộc hội thoại → nghĩ đầu tiên đến API stateless: ứng dụng phải gửi lại toàn bộ lịch sử trong mảng messages ở mỗi request._

## Câu 78 (ID t1q78) - _Chọn 1_

Your home renovation planning assistant uses a system prompt defining an expert contractor persona with specific guidelines: always ask about budget, suggest alternatives at multiple price points, and confirm timeline requirements. During testing, responses follow these guidelines for turns 1-4, but by turn 7, the assistant gives generic advice without asking about budget or timeline. The conversation is only 2,000 tokens—well within the context window. What is the most likely cause?

> Trợ lý lập kế hoạch cải tạo nhà của bạn dùng một system prompt định nghĩa persona nhà thầu chuyên gia với các hướng dẫn cụ thể: luôn hỏi về ngân sách, đề xuất các phương án thay thế ở nhiều mức giá, và xác nhận yêu cầu về thời gian. Trong quá trình kiểm thử, các phản hồi tuân theo các hướng dẫn này ở lượt 1-4, nhưng đến lượt 7, trợ lý đưa ra lời khuyên chung chung mà không hỏi về ngân sách hay thời gian. Cuộc hội thoại chỉ tổng cộng 2,500 token. Nguyên nhân có khả năng nhất là gì?

- A. The model's attention on system prompt instructions naturally weakens as turns accumulate.
- B. System prompts only establish initial behavior and don't persist across all turns.
- **C. The system prompt is only sent with the first API request.** ✅
- D. The assistant's accumulated responses are diluting the system prompt's influence.

**Đáp án đúng: C**

_Mẹo: Hành vi system prompt mất dần dù hội thoại ngắn, còn rất xa giới hạn context → nghi system prompt không được gửi lại ở các request sau (API stateless), không phải context quá dài._

## Câu 79 (ID t1q79) - _Chọn 1_

Users report that during extended conversations, the AI loses track of specific topics, examples, and preferences they mentioned earlier in the session. Your current implementation uses a sliding window that keeps only the most recent 25 message pairs to stay within context limits. What's the most effective approach to maintain awareness of earlier conversation content while managing context size?

> Người dùng báo cáo rằng trong các cuộc hội thoại kéo dài, AI mất dấu các chủ đề, ví dụ và sở thích cụ thể mà họ đã đề cập trước đó trong phiên. Triển khai hiện tại của bạn dùng một sliding window chỉ giữ 25 cặp tin nhắn gần nhất để nằm trong giới hạn context. Cách tiếp cận hiệu quả nhất để duy trì nhận biết về nội dung hội thoại trước đó trong khi quản lý kích thước context là gì?

- A. Increase the window size to 50 message pairs to retain more conversation history before truncation.
- B. Add a separate API call each turn to summarize messages being dropped, prepending this running summary to the conversation.
- C. Implement vector similarity search over the full conversation history, retrieving relevant past messages for each user query.
- **D. Replace the sliding window with a hybrid approach: summarize older messages while keeping recent messages verbatim.** ✅

**Đáp án đúng: D**

_Mẹo: Sliding window làm mất nội dung cũ → chọn phương pháp hybrid: tóm tắt tin nhắn cũ, giữ nguyên văn tin nhắn gần đây; cắt đơn thuần mất thông tin, giữ toàn bộ thì phình context._

## Câu 80 (ID t1q80) - _Chọn 1_

During QA testing, you notice that Claude follows your system prompt guidelines consistently in the first 10- 15 turns, but by turn 25-30, responses begin deviating—using informal tone when formality was specified, occasionally skipping required formatting, or providing information types the guidelines restrict. Conversation length is well within context limits (typically 30,000 tokens out of 200,000 available). What's the most effective approach to maintain consistent behavior throughout extended conversations?

> Trong kiểm thử QA, bạn nhận thấy Claude tuân theo các hướng dẫn trong system prompt của bạn một cách nhất quán trong 10-15 lượt đầu, nhưng đến lượt 25-30, các phản hồi bắt đầu lệch hướng—dùng giọng điệu thân mật khi đã chỉ định trang trọng, đôi khi bỏ qua định dạng bắt buộc, hoặc cung cấp các loại thông tin mà hướng dẫn hạn chế. Độ dài hội thoại nằm trong giới hạn context (thường là 30,000 token trên 200,000 khả dụng). Cách tiếp cận hiệu quả nhất để duy trì hành vi nhất quán trong suốt các cuộc hội thoại kéo dài là gì?

- A. Automatically start a new conversation after 20 turns, passing a summary of the prior context to maintain continuity.
- **B. Insert user-role messages that reinforce critical guidelines at natural conversation breakpoints, especially before complex requests.** ✅
- C. Move behavioral guidelines from the system prompt into the first user message.
- D. Implement post-response validation that regenerates each response until it conforms to the specified guidelines.

**Đáp án đúng: B**

_Mẹo: Tuân thủ system prompt giảm dần ở hội thoại dài dù context còn dư → chèn lại nhắc nhở guideline quan trọng bằng user-role message tại các điểm ngắt; tăng context window không giải quyết._

## Câu 81 (ID t1q81) - _Chọn 1_

During a conversation about order tracking, your external system receives a webhook indicating the user's package has shipped. The user is actively chatting and will likely send a follow-up message soon. You want the assistant to naturally incorporate this status change in its next response. What's the most effective approach?

> Trong một cuộc hội thoại về theo dõi đơn hàng, hệ thống bên ngoài của bạn nhận được một webhook cho biết gói hàng của người dùng đã được gửi đi. Người dùng đang trò chuyện tích cực và nhiều khả năng sẽ sớm gửi tin nhắn tiếp theo. Bạn muốn trợ lý đưa thay đổi trạng thái này vào phản hồi tiếp theo của nó một cách tự nhiên. Cách tiếp cận hiệu quả nhất là gì?

- A. Immediately send an API request with the update as a synthetic user message, generating an unsolicited assistant response.
- B. Append the status update as a prefix to the next user message before calling the API.
- C. Configure the assistant to call a get_order_status tool at the start of every response.
- **D. Add the current shipping status to the system prompt before the next API call.** ✅

**Đáp án đúng: D**

_Mẹo: Có sự kiện bên ngoài cần Claude phản ánh tự nhiên ở lượt sau → đưa trạng thái hiện tại vào system prompt trước API call kế tiếp; không đợi user hỏi hay sửa lịch sử._

## Câu 82 (ID t1q82) - _Chọn 1_

Users report that responses feel repetitive across turns—each message begins with phrases like "Certainly!" or "I'd be happy to help!" even deep into conversations. You want responses to feel more natural, without these repetitive openers. What's the most effective approach?

> Người dùng phản ánh rằng các phản hồi có cảm giác lặp đi lặp lại giữa các lượt — mỗi tin nhắn đều mở đầu bằng những cụm như "Certainly!" hoặc "I'd be happy to help!" ngay cả khi cuộc hội thoại đã diễn ra khá sâu. Bạn muốn các phản hồi tự nhiên hơn, không có những câu mở đầu lặp lại này. Cách tiếp cận hiệu quả nhất là gì?

- **A. Add system prompt instructions specifying phrases to avoid, such as "Never begin responses with 'Certainly' or similar affirmations"** ✅
- B. Implement post-processing to detect and strip common greeting phrases from response beginnings
- C. Append a partial assistant message with a direct response opening that the model will continue from
- D. Lower the temperature parameter to make response openings more deterministic and less variable

**Đáp án đúng: A**

_Mẹo: Lỗi phong cách lặp lại ở mọi lượt (câu mở đầu rập khuôn) → hướng dẫn rõ trong system prompt các cụm cần tránh; vấn đề style nhất quán xử lý bằng chỉ dẫn nhất quán, không cần kiến trúc phức tạp._

## Câu 83 (ID t1q83) - _Chọn 1_

Users frequently send ambiguous requests like "book a venue for the party" without specifying date, guest count, or budget. Your evaluation shows the assistant asks an average of 4.2 clarifying questions before taking any action, causing 35% of users to abandon mid-conversation. However, when you reduce questions, users sometimes receive recommendations that don't match their preferences. What's the most effective approach to improve this trade-off?

> Người dùng thường gửi các yêu cầu mơ hồ như "book a venue for the party" mà không nêu ngày, số lượng khách hay ngân sách. Đánh giá của bạn cho thấy trợ lý đặt trung bình 4,2 câu hỏi làm rõ trước khi thực hiện bất kỳ hành động nào, khiến 35% người dùng bỏ dở giữa cuộc hội thoại. Tuy nhiên, khi bạn giảm bớt số câu hỏi, đôi khi người dùng nhận được các gợi ý không khớp với sở thích của họ. Cách tiếp cận hiệu quả nhất để cải thiện sự đánh đổi này là gì?

- **A. Instruct the assistant to state explicit assumptions based on conversation history, proceed with recommendations while inviting corrections, and reserve clarifying questions only for irreversible actions like confirming bookings.** ✅
- B. Configure the assistant to consolidate all clarifying questions into a single compound question (e.g., "What date, guest count, and budget are you considering?") to reduce the total number of conversational turns.
- C. Implement a structured intake form that collects all required parameters (date, guest count, budget, venue type) upfront before the assistant begins providing any recommendations.
- D. Configure the assistant to proceed with reasonable defaults (medium-sized venue, next weekend, moderate budget) without explicitly stating these assumptions, allowing users to provide corrections if results don't match expectations.

**Đáp án đúng: A**

_Mẹo: Hỏi làm rõ quá nhiều gây bỏ cuộc, hỏi ít thì sai ý → nêu giả định rõ ràng, tiến hành và mời chỉnh sửa; chỉ hỏi trước với hành động không thể hoàn tác._

## Câu 84 (ID t1q84) - _Chọn 1_

Your conversational AI tutor has a 2,800-token system prompt containing teaching methodology, persona guidelines, and detailed written instructions for adapting explanations to different proficiency levels. User testing reveals that in conversations exceeding 12 turns (approximately 4,000 tokens of conversation history), the assistant increasingly ignores the proficiency-adaptation guidelines, defaulting to intermediate-level explanations regardless of the learner's stated level. What's the most effective approach to ensure consistent adherence to these guidelines throughout extended conversations?

> Trợ lý gia sư AI hội thoại của bạn có system prompt dài 2.800 token chứa phương pháp giảng dạy, hướng dẫn về persona và các chỉ dẫn viết chi tiết để điều chỉnh lời giải thích cho các trình độ khác nhau. Thử nghiệm với người dùng cho thấy trong các cuộc hội thoại vượt quá 12 lượt (khoảng 4.000 token lịch sử hội thoại), trợ lý ngày càng bỏ qua các hướng dẫn thích ứng theo trình độ, mặc định đưa ra lời giải thích ở mức trung cấp bất kể trình độ mà người học đã nêu. Cách tiếp cận hiệu quả nhất để đảm bảo tuân thủ nhất quán các hướng dẫn này trong suốt các cuộc hội thoại kéo dài là gì?

- A. Inject a condensed reminder of the proficiency requirements into the conversation as a system message every 4-5 turns.
- **B. Replace the verbose proficiency guidelines with few-shot examples demonstrating appropriate responses at each proficiency level, showing concrete differences in vocabulary, complexity, and explanation depth.** ✅
- C. After each assistant response, make a separate API call to evaluate whether the difficulty level matched the learner's profile, regenerating responses that don't align.
- D. Restructure the system prompt to place the proficiency-adaptation rules in a clearly-marked final section immediately before the conversation history begins.

**Đáp án đúng: B**

_Mẹo: Guideline dài dòng bị bỏ qua dần ở hội thoại dài, cần hành vi theo mức độ cụ thể → thay mô tả dài bằng few-shot examples minh họa từng mức; ví dụ cụ thể ổn định hơn chỉ dẫn trừu tượng._

## Câu 85 (ID t1q85) - _Chọn 1_

The system routes documents with extraction confidence below 85% to human review. A quarterly audit reveals that 12% of high-confidence extractions (>85%) also contain errors—cases where the model finds plausible-but-incorrect values. Error sources vary: comparison tables showing competitor specs, appendices referencing different product variants, and ambiguous phrasing the model misinterprets. You need a sustainable strategy to catch these high-confidence errors and measure whether improvements reduce the error rate over time. What approach is most effective?

> Hệ thống chuyển các tài liệu có độ tin cậy trích xuất dưới 85% sang con người xem xét. Một đợt kiểm toán hằng quý cho thấy 12% các lần trích xuất có độ tin cậy cao (>85%) cũng chứa lỗi — đó là những trường hợp mô hình tìm ra các giá trị hợp lý nhưng không chính xác. Nguồn lỗi rất đa dạng: các bảng so sánh thông số của đối thủ, các phụ lục tham chiếu đến các biến thể sản phẩm khác, và cách diễn đạt mơ hồ mà mô hình hiểu sai. Bạn cần một chiến lược bền vững để phát hiện các lỗi có độ tin cậy cao này và đo lường xem các cải tiến có làm giảm tỷ lệ lỗi theo thời gian hay không. Cách tiếp cận nào hiệu quả nhất?

- A. Add a verification pass that re-extracts from each high-confidence document, flagging cases where the two extraction attempts produce different results.
- B. Lower the confidence threshold from 85% to 70%, routing a larger volume of extractions to human review.
- C. Implement heuristic rules that flag documents containing comparison tables or appendices for review regardless of confidence score.
- **D. Implement stratified random sampling reviewing a fixed percentage of high-confidence extractions weekly, enabling error rate measurement and novel pattern detection.** ✅

**Đáp án đúng: D**

_Mẹo: Lỗi nằm trong nhóm confidence cao lọt qua ngưỡng → cần stratified random sampling định kỳ để đo error rate và phát hiện pattern mới; không tin tuyệt đối vào confidence score._

## Câu 86 (ID t1q86) - _Chọn 1_

Your research assistant helps users analyze academic papers over extended conversations. User testing reveals a recurring issue: after conversations exceed 60K tokens, users ask follow-up questions requiring precise numerical details from papers discussed earlier—sample sizes, exact p-values, specific inclusion criteria. Your current approach summarizes paper discussions after 8 turns to stay within context limits. Users report that responses to these precision-dependent questions are often hedged or inaccurate. What's the most effective architectural change?

> Trợ lý nghiên cứu của bạn giúp người dùng phân tích các bài báo học thuật qua các cuộc hội thoại kéo dài. Thử nghiệm với người dùng cho thấy một vấn đề lặp lại: sau khi cuộc hội thoại vượt quá 60K token, người dùng đặt các câu hỏi tiếp theo đòi hỏi các chi tiết số liệu chính xác từ những bài báo đã thảo luận trước đó — cỡ mẫu, giá trị p chính xác, tiêu chí đưa vào cụ thể. Cách tiếp cận hiện tại của bạn là tóm tắt phần thảo luận về bài báo sau 8 lượt để nằm trong giới hạn context. Người dùng phản ánh rằng các câu trả lời cho những câu hỏi đòi hỏi độ chính xác này thường mang tính nước đôi hoặc không chính xác. Thay đổi kiến trúc hiệu quả nhất là gì?

- A. Keep source text from methodology and results sections in context permanently, while summarizing only the conversational discussion and interpretation portions.
- B. Use a separate Claude call with explicit instructions to generate higher-fidelity summaries that preserve all numerical details and statistical values.
- C. Implement retrieval that re-injects relevant paper sections when the user's question suggests they need specific numerical details.
- **D. Maintain a structured database of key facts extracted from each paper (sample sizes, statistics, methods) and retrieve relevant entries into context when precision-dependent questions are detected.** ✅

**Đáp án đúng: D**

_Mẹo: Cần số liệu chính xác nhưng tóm tắt làm mất chi tiết → trích facts quan trọng vào kho có cấu trúc và truy xuất vào context khi cần; tóm tắt văn xuôi không bảo toàn số liệu chính xác._

## Câu 87 (ID t1q87) - _Chọn 1_

A security audit requires updating your authentication library from v2 to v3. The migration guide documents breaking changes: authenticate() now returns a Promise instead of accepting a callback, the User type has restructured fields, and three deprecated methods were removed. Grep shows the library is imported in 45 files across several modules. What's the most effective approach?

> Một cuộc kiểm toán bảo mật yêu cầu nâng cấp thư viện xác thực của bạn từ v2 lên v3. Hướng dẫn migration ghi lại các thay đổi gây phá vỡ (breaking changes): authenticate() giờ trả về một Promise thay vì nhận một callback, kiểu User có các trường được cấu trúc lại, và ba phương thức đã bị loại bỏ (deprecated) đã được gỡ bỏ. Grep cho thấy thư viện được import trong 45 tệp thuộc nhiều module. Cách tiếp cận hiệu quả nhất là gì?

- A. Create a custom slash command encapsulating the migration transformations, then execute it against each file without prior codebase exploration.
- B. Update the dependency version, run the test suite, and use Claude Code to fix each failure as it appears.
- **C. Enter plan mode to explore library usage across modules, map affected code paths, then create a migration strategy before implementing.** ✅
- D. Paste the migration guide's breaking changes into your prompt and use direct execution to update all usages across the 45 files.

**Đáp án đúng: C**

_Mẹo: Thay đổi lớn, có breaking changes, ảnh hưởng nhiều file/module → vào plan mode để khám phá và lập chiến lược di chuyển trước khi sửa; tác vụ nhỏ một file thì làm trực tiếp._

## Câu 88 (ID t1q88) - _Chọn 1_

You've asked Claude Code to build a PDF report generation feature. The initial implementation queries the database correctly, but the output has formatting issues: table columns are too narrow causing content truncation, dates display without proper formatting, and page break handling is incorrect. You've noticed these issues interact— changing column widths affects how dates render, and page breaks depend on content height. What's the most effective approach for iterating toward a working solution?

> Bạn đã yêu cầu Claude Code xây dựng tính năng tạo báo cáo PDF. Bản triển khai ban đầu truy vấn cơ sở dữ liệu đúng, nhưng đầu ra có các vấn đề về định dạng: các cột của bảng quá hẹp khiến nội dung bị cắt, ngày tháng hiển thị không đúng định dạng, và việc xử lý ngắt trang không chính xác. Bạn nhận thấy các vấn đề này tác động lẫn nhau — thay đổi độ rộng cột ảnh hưởng đến cách hiển thị ngày tháng, và ngắt trang phụ thuộc vào chiều cao nội dung. Cách tiếp cận hiệu quả nhất để lặp dần tới một giải pháp hoạt động được là gì?

- **A. Address the column width issue first with specific measurements, verify it works, then fix date formatting within the corrected columns, then adjust page breaks— testing after each change.** ✅
- B. Show Claude an example of a correctly formatted report and ask it to match that output, rather than listing the specific technical issues.
- C. Start fresh with a detailed prompt specifying all formatting requirements upfront.
- D. Provide all three issues in a single detailed message with exact specifications for each, allowing Claude to address them together in one update.

**Đáp án đúng: A**

_Mẹo: Nhiều vấn đề phụ thuộc lẫn nhau → xử lý tuần tự từng vấn đề theo thứ tự phụ thuộc, kiểm chứng sau mỗi bước; không gộp tất cả vào một prompt khi các thay đổi tác động qua lại._

## Câu 89 (ID t1q89) - _Chọn 1_

You're implementing a new payment processing module that must follow your project's established patterns for database transactions, error handling, and audit logging. You've identified three existing modules that exemplify these patterns: db_utils.py, error_handlers.py, and audit_logger.py. This is a one-off integration task—these patterns are well-documented in your team wiki and don't need additional project-level documentation. What's the most effective approach?

> Bạn đang triển khai một module xử lý thanh toán mới phải tuân theo các mẫu (pattern) đã được thiết lập của dự án về giao dịch cơ sở dữ liệu, xử lý lỗi và ghi nhật ký kiểm toán. Bạn đã xác định ba module hiện có minh họa các mẫu này: db_utils.py, error_handlers.py và audit_logger.py. Đây là tác vụ tích hợp một lần — các mẫu này đã được ghi chép đầy đủ trong wiki của nhóm và không cần thêm tài liệu ở cấp dự án. Cách tiếp cận hiệu quả nhất là gì?

- A. Ask Claude to explore your codebase to find and understand the transaction, error handling, and logging patterns before generating the new module.
- **B. Use @references to include the three modules directly in your prompt, giving Claude concrete code examples of the patterns to follow.** ✅
- C. Add documentation of each pattern to your CLAUDE.md file, establishing them as project conventions that Claude will apply automatically.
- D. Describe the patterns from the three modules in natural language in your prompt, explaining the transaction handling approach, error format, and logging conventions Claude should follow.

**Đáp án đúng: B**

_Mẹo: Tác vụ một lần, đã có module mẫu cụ thể → dùng @references đưa trực tiếp file mẫu vào prompt; không cần tạo CLAUDE.md hay tài liệu cấp project cho việc dùng một lần._

## Câu 90 (ID t1q90) - _Chọn 1_

Your monorepo contains shared coding standards in /docs/standards/security-rules.md (for services handling user data), testing-patterns.md (for all packages), and api-conventions.md (for API-facing services). Your 15 packages are organized by feature domain (/packages/auth/, /packages/billing/, /packages/notifications/, etc.) without naming conventions indicating which handle user data or expose APIs. Package maintainers are expected to configure their own local development settings, as they understand their package's domain requirements. Currently, all package CLAUDE.md files duplicate all three standards, applying irrelevant guidance. What's the most effective approach?

> Monorepo của bạn chứa các tiêu chuẩn lập trình dùng chung trong /docs/standards/security-rules.md (cho các service xử lý dữ liệu người dùng), testing-patterns.md (cho tất cả các package) và api-conventions.md (cho các service hướng API). 15 package của bạn được tổ chức theo miền tính năng (/packages/auth/, /packages/billing/, /packages/notifications/, v.v.) mà không có quy ước đặt tên nào cho biết package nào xử lý dữ liệu người dùng hoặc cung cấp API. Những người bảo trì package được kỳ vọng tự cấu hình các thiết lập phát triển cục bộ của mình vì họ hiểu các yêu cầu miền của package. Hiện tại, tất cả các tệp CLAUDE.md của package đều sao chép cả ba tiêu chuẩn, áp dụng những hướng dẫn không liên quan. Cách tiếp cận hiệu quả nhất là gì?

- **A. Use @imports in each package's CLAUDE.md to reference only the specific standard files relevant to that package, based on the maintainer's domain knowledge.** ✅
- B. Create claude/rules/ files for each standard with YAML frontmatter paths listing every package directory where that standard should apply.
- C. Create a shared-standards.nd that uses @imports to combine all three standards, then have each package's CLAUDE.md import that combined file.
- D. Put all standards in the root CLAUDE.md with override instructions like "ignore security-rules.md when working in packages that don't handle user data."

**Đáp án đúng: A**

_Mẹo: Quy chuẩn chỉ áp dụng cho một số package và không có quy ước tên nhận diện → mỗi package dùng @imports tham chiếu đúng file chuẩn liên quan, tránh nhân bản toàn bộ._

## Câu 91 (ID t1q91) - _Chọn 1_

The system needs to extract candidate information (name, contact details, skills, work experience, education) from uploaded resumes. The extracted data must strictly conform to a predefined JSON schema, as missing required fields or incorrect data types will cause downstream validation failures. What is the most reliable approach to ensure Claude's output consistently matches the schema?

> Hệ thống cần trích xuất thông tin ứng viên (tên, thông tin liên hệ, kỹ năng, kinh nghiệm làm việc, học vấn) từ các sơ yếu lý lịch được tải lên. Dữ liệu trích xuất phải tuân thủ nghiêm ngặt một JSON schema được định nghĩa trước, vì thiếu các trường bắt buộc hoặc sai kiểu dữ liệu sẽ gây lỗi xác thực ở các bước phía sau. Cách tiếp cận đáng tin cậy nhất để đảm bảo đầu ra của Claude luôn khớp với schema là gì?

- **A. Define a tool with an input schema matching your required JSON structure and extract the data from Claude's tool_use response.** ✅
- B. Make two separate API calls—first extracting information as text, then asking Claude to format that text as JSON.
- C. Include detailed JSON formatting instructions and a template example in the system prompt, asking Claude to output only valid JSON.
- D. Parse Claude's text response with regex patterns to extract JSON objects, using retry logic for malformed responses.

**Đáp án đúng: A**

_Mẹo: Output phải khớp schema JSON cố định → chọn tool có input schema đúng cấu trúc và đọc dữ liệu từ tool_use; đây là cách đáng tin cậy hơn chỉ nhắc JSON trong prompt._

## Câu 92 (ID t1q92) - _Chọn 1_

Anthropic's tool use documentation states: "Write instructive error messages. Instead of generic errors like 'failed', include what went wrong and what Claude should try next." A billing dispute agent uses lookup_order, which catches all exceptions and returns a tool_result with is_error: true and the message "execution failed". Monitoring shows two failure modes: the agent retries the identical call until hitting the turn limit, or it immediately calls escalate_to_human without trying alternative tools. Which change follows the documented recommendation and gives Claude the information it needs to select the correct recovery action for each error type?

> Tài liệu về tool use của Anthropic nêu: "Write instructive error messages. Instead of generic errors like 'failed', include what went wrong and what Claude should try next." Một agent xử lý tranh chấp thanh toán dùng lookup_order, công cụ này bắt mọi ngoại lệ và trả về một tool_result với is_error: true cùng thông điệp "execution failed". Việc giám sát cho thấy hai kiểu lỗi: agent thử lại cùng một lệnh gọi y hệt cho đến khi chạm giới hạn lượt, hoặc nó gọi escalate_to_human ngay lập tức mà không thử các công cụ thay thế. Thay đổi nào tuân theo khuyến nghị trong tài liệu và cung cấp cho Claude thông tin cần thiết để chọn đúng hành động khắc phục cho từng loại lỗi?

- **A. Return error-type-specific messages with is_error: true, e.g., "order not found-try get_customer to search by phone" for data errors and "Database timeout (transient)-retry should succeed" for infrastructure errors.** ✅
- B. Implement retry logic with exponential backoff inside each tool implementation so transient errors are resolved transparently within the tool before any failure result is surfaced to Claude in the agentic loop.
- C. Remove is_error: true and return the error details as normal tool content, so Claude reasons about the response as data rather than treating it as a flagged failure condition that biases retry behavior.
- D. Add an error classification step in the agentic loop that intercepts tool errors before Claude sees them, tags each as "retry" "try_alternative," or "escalate," and adds that recommendation to the tool result.

**Đáp án đúng: A**

_Mẹo: Agent không biết cách phục hồi từ lỗi chung chung → trả lỗi theo loại với is_error: true, nêu nguyên nhân và hướng thử tiếp (data error đổi tool, lỗi tạm thời thì retry)._

## Câu 93 (ID t1q93) - _Chọn 1_

Production logs reveal inconsistent error handling: when tool_code fails, the agent sometimes retries 5 times (even if the tool_id doesn't exist), sometimes escalates immediately (premature for temporary network issues), and sometimes adds user-friendly explanation (inappropriate when the issue is a backend permission error). Investigation shows four MCP tool returns uniform error responses: {"status": "error", "content": "{"type": "Error", "message": "Operation failed."}"}. The agent learns different types. What's the most effective improvement?

> Nhật ký production cho thấy việc xử lý lỗi không nhất quán: khi tool_code thất bại, agent đôi khi thử lại 5 lần (kể cả khi tool_id không tồn tại), đôi khi chuyển cấp (escalate) ngay lập tức (quá sớm đối với các sự cố mạng tạm thời), và đôi khi thêm lời giải thích thân thiện với người dùng (không phù hợp khi sự cố là lỗi quyền truy cập ở backend). Điều tra cho thấy bốn công cụ MCP trả về các phản hồi lỗi đồng nhất: {"status": "error", "content": "{"type": "Error", "message": "Operation failed."}"}. Agent học được các loại khác nhau. Cải tiến hiệu quả nhất là gì?

- A. Add a few-shot examples to the system prompt demonstrating how to interpret error message patterns and select appropriate responses for each.
- **B. Enhance error responses with structured metadata. Include error_category (transient/retriable/permission), reason, and a description of what caused the failure.** ✅
- C. Implement retry logic with exponential backoff in your MCP server for all errors, returning to the agent only after retries are exhausted.
- D. Create an analyze_error MCP tool the agent calls after any failure to determine the error category and recommended action.

**Đáp án đúng: B**

_Mẹo: Agent xử lý lỗi không nhất quán vì mọi lỗi giống nhau → trả error có metadata cấu trúc (error_category transient/retriable/permission, reason, mô tả) để agent chọn đúng cách phản ứng._

## Câu 94 (ID t1q94) - _Chọn 1_

Your code review prompts include both implementation changes and the corresponding test file, but the LLM's review comments fail to point out untested code paths. Analysis reveals the model correctly flags functions that have no tests at all, but fails to identify when conditional branches or error-handling paths within tested functions that have no tests at all, but fails to identify when conditional branches or error-handling paths within tested functio lack coverage. What's the most effective way to improve detection of branch-level coverage gaps without overcomplicating the pipeline?

> Các prompt review mã của bạn bao gồm cả các thay đổi triển khai và tệp kiểm thử tương ứng, nhưng các nhận xét review của LLM không chỉ ra được các đường dẫn mã chưa được kiểm thử. Phân tích cho thấy mô hình gắn cờ đúng các hàm hoàn toàn không có kiểm thử, nhưng không nhận diện được khi các nhánh điều kiện hoặc đường dẫn xử lý lỗi bên trong các hàm đã được kiểm thử hoàn toàn không có kiểm thử, nhưng không nhận diện được khi các nhánh điều kiện hoặc đường dẫn xử lý lỗi bên trong các hàm đã được kiểm thử thiếu độ bao phủ. Cách hiệu quả nhất để cải thiện việc phát hiện các lỗ hổng độ bao phủ ở cấp nhánh mà không làm phức tạp hóa pipeline là gì?

- A. Implement a multi-pass pipeline where separate LLM calls first extract all conditional branches, then cross-reference each against test assertions in a second pass.
- B. Add explicit instructions directing the model to enumerate each conditional branch and exception path, then verify each has a corresponding test assertion.
- C. Restructure the prompt to interleave implementation and tests, presenting each function followed immediately by its test cases
- **D. Include few-shot examples showing code with an uncovered branch paired with the review comment identifying the specific missing test case.** ✅

**Đáp án đúng: D**

_Mẹo: Model bỏ sót một kiểu lỗi cụ thể (nhánh chưa được test) nhưng pipeline đơn giản → thêm few-shot examples cặp code-với-nhận xét đúng; hạn chế dựng pipeline phức tạp thừa._

## Câu 95 (ID t1q95) - _Chọn 1_

Your pipeline uses a tool called extract_metadata with a JSON schema for paper details. You've also defined lookup_citations and verify_doi tools for enrichment. During testing, you notice that when users include requests like "extract the metadata and tell me how cited it is," Claude sometimes calls lookup_citations first, which fails because it needs the DOI that extract_metadata would provide. What's the most effective way to ensure structured metadata extraction happens first?

> Pipeline của bạn dùng một công cụ gọi là extract_metadata với một JSON schema cho thông tin bài báo. Bạn cũng đã định nghĩa các công cụ lookup_citations và verify_doi để làm giàu dữ liệu. Trong quá trình thử nghiệm, bạn nhận thấy rằng khi người dùng đưa vào các yêu cầu như "extract the metadata and tell me how cited it is," Claude đôi khi gọi lookup_citations trước, và lệnh gọi này thất bại vì nó cần DOI mà extract_metadata sẽ cung cấp. Cách hiệu quả nhất để đảm bảo việc trích xuất metadata có cấu trúc diễn ra trước là gì?

- **A. Set tool_choice to {"type": "tool", "name": "extract_metadata"} and process the enrichment requests in subsequent turns after receiving the extracted metadata.** ✅
- B. Set tool_choice to "any" so Claude must use a tool, combined with system prompt instructions prioritizing extract_metadata.
- C. Set tool_choice to "auto" and reorder the tool definitions so extract_metadata appears first in the tools array, since Claude prioritizes earlier-listed tools.
- D. Set tool_choice to {"type": "tool", "name": "extract_metadata"} for every API call in the pipeline, ensuring Claude always extracts metadata before any enrichment can occur.

**Đáp án đúng: A**

_Mẹo: Cần một bước phải chạy trước các tool phụ thuộc → ép tool_choice vào tool cụ thể ở lượt đầu, rồi xử lý bước làm giàu ở lượt sau khi đã có output._

## Câu 96 (ID t1q96) - _Chọn 1_

Your pipeline reviews every PR using a single API call with a static prompt containing the diff and full text of each changed file — unchanged files are not included. Reviews are posted asynchronously and don't block PR creation. Developers report that reviews consistently miss bugs involving cross-file interactions — for example, a PR renames a function's parameters but the review doesn't flag callers in unchanged files that still use the old argument order. Evaluation shows cross-file bugs account for 35% of production incidents from reviewed PRs. What is the most effective change to your review design?

> Pipeline của bạn review mọi PR bằng một lệnh gọi API duy nhất với một prompt tĩnh chứa diff và toàn văn của từng tệp bị thay đổi — các tệp không thay đổi không được đưa vào. Các review được đăng không đồng bộ và không chặn việc tạo PR. Các lập trình viên phản ánh rằng các review liên tục bỏ sót các lỗi liên quan đến tương tác giữa nhiều tệp — ví dụ, một PR đổi tên các tham số của một hàm nhưng review không gắn cờ các nơi gọi trong các tệp không thay đổi vẫn dùng thứ tự đối số cũ. Đánh giá cho thấy các lỗi liên tệp chiếm 35% các sự cố production từ các PR đã được review. Thay đổi hiệu quả nhất đối với thiết kế review của bạn là gì?

- **A. Redesign the review as a turn-limited agentic task where the model can read files and search the codebase via tools, following references to verify cross-file findings.** ✅
- B. Run parallel review passes per changed file with direct dependents included in each pass, then aggregate and deduplicate findings using a final summarization call.
- C. Use static analysis to build a dependency graph of changed code, then expand the prompt to include all files within two dependency hops of any changed file.
- D. Add chain-of-thought instructions asking the model to list all external references in the diff, then reason step-by-step about how each change might affect callers in other files.

**Đáp án đúng: A**

_Mẹo: Bỏ sót lỗi cross-file do prompt tĩnh thiếu context → chuyển sang agentic review có giới hạn lượt, cho phép đọc file và tìm kiếm codebase để xác minh; nhồi thêm prompt không đủ._

## Câu 97 (ID t1q97) - _Chọn 1_

Your search Flights tool calls an external airline API that occasionally returns a 503 Service Unavailable error. What is the most effective way to handle this error in your tool implementation?

> Công cụ search Flights của bạn gọi một API hãng hàng không bên ngoài, API này thỉnh thoảng trả về lỗi 503 Service Unavailable. Cách hiệu quả nhất để xử lý lỗi này trong phần triển khai công cụ của bạn là gì?

- A. Return an empty flight list as if the search succeeded but found no matching flights.
- B. Log the error internally and return an empty response, letting the model continue without the flight data.
- C. Return an error message in the tool result explaining the service is temporarily unavailable.
- **D. Automatically retry the request up to five times with exponential backoff before returning results to the agent.** ✅

**Đáp án đúng: D**

_Mẹo: Lỗi tạm thời (503, timeout) từ API ngoài → tool tự retry với exponential backoff bên trong; chỉ trả lỗi cho agent khi retry hết hoặc lỗi không thể tự hồi phục._

## Câu 98 (ID t1q98) - _Chọn 1_

Your agent has a log_workout tool that accepts exercise_type (string), value (number), and measurement (string). Production monitoring shows the agent frequently passes mismatched combinations-using measurement: "reps" for cardio exercises like running, or measurement: "miles" for strength exercises like bench press. Your exercises naturally divide into two categories: cardio (measured in time or distance) and strength (measured in reps and sets). 23% of tool calls have invalid combinations. What approach would most effectively reduce these errors?

> Agent của bạn có một công cụ log_workout nhận exercise_type (string), value (number) và measurement (string). Giám sát production cho thấy agent thường xuyên truyền các tổ hợp không khớp — dùng measurement: "reps" cho các bài cardio như chạy bộ, hoặc measurement: "miles" cho các bài sức mạnh như bench press. Các bài tập của bạn chia tự nhiên thành hai nhóm: cardio (đo bằng thời gian hoặc quãng đường) và sức mạnh (đo bằng số lần lặp và số hiệp). 23% các lệnh gọi công cụ có tổ hợp không hợp lệ. Cách tiếp cận nào giảm các lỗi này hiệu quả nhất?

- A. Add explicit examples to the tool description showing valid combinations (e.g., "For running: use minutes or miles. For push-ups: use reps") with constraints for each exercise category.
- B. Implement server-side validation returning descriptive errors for invalid combinations, allowing the agent to retry with corrections.
- C. Add enum constraints on measurement limiting values to "minutes", "miles", "reps", or "sets" to prevent arbitrary measurement strings.
- **D. Split into log_cardio_workout (with duration_minutes or distance_miles parameters) and log_strength_workout (with reps and sets parameters).** ✅

**Đáp án đúng: D**

_Mẹo: Agent hay truyền tổ hợp tham số không hợp lệ giữa các nhóm → tách thành tool chuyên biệt theo nhóm, mỗi tool có tham số riêng, để thiết kế ngăn lỗi ngay từ interface._

## Câu 99 (ID t1q99) - _Chọn 1_

During initial testing, you notice that Claude doesn't seem to remember vocabulary words from earlier in the conversation. When a student asks "Can you quiz me on those words?", responds as if no words have been discussed. What is the most likely explanation?

> Trong quá trình thử nghiệm ban đầu, bạn nhận thấy Claude dường như không nhớ các từ vựng từ đầu cuộc hội thoại. Khi một học sinh hỏi "Can you quiz me on those words?", nó phản hồi như thể chưa có từ nào được thảo luận. Giải thích nào có khả năng nhất?

- **A. You're not including prior messages in each API request—the stateless API doesn't retain conversation history.** ✅
- B. The model's context window has filled up, causing earlier conversation content to be dropped.
- C. Your system prompt needs explicit instructions telling Claude to remember information from earlier turns.
- D. You need to enable conversation persistence by passing a session ID parameter with each API call.

**Đáp án đúng: A**

_Mẹo: Claude 'không nhớ' các lượt trước → nguyên nhân thường là API stateless: ứng dụng chưa gửi lại lịch sử tin nhắn trong mỗi request._

## Câu 100 (ID t1q100) - _Chọn 1_

A new user's first message is "Set up my focus music," This could mean configure preferences, create a playlist, or play music immediately. Your system supports all three actions. What's the effective approach?

> Tin nhắn đầu tiên của một người dùng mới là "Set up my focus music," Điều này có thể nghĩa là cấu hình tùy chọn, tạo danh sách phát hoặc phát nhạc ngay lập tức. Hệ thống của bạn hỗ trợ cả ba hành động. Cách tiếp cận hiệu quả là gì?

- **A. Ask one clarifying question about action type: play now or configure for later** ✅
- B. Start preference configuration by asking about genres, temps, and artists they prefer for focus.
- C. Play popular focus tracks Immediately and let the user redirect if needed
- D. Create a new "Focus" playlist with curated tracks and notify the user it's ready.

**Đáp án đúng: A**

_Mẹo: Yêu cầu mơ hồ với vài ý nghĩa khác biệt, ít tác động → hỏi đúng một câu làm rõ về loại hành động; đừng đoán bừa hay hỏi dồn dập nhiều câu._

## Câu 101 (ID t1q101) - _Chọn 1_

Your conversational assistant frequently generates multiple clarifying questions when users make ambiguous requests. When a user asks "Can you help me with the report?", the assistant responds: "I'd be happy to help! Could you tell me: 1) Which report? 2) What kind of help—drafting, reviewing, or formatting? 3) What's your deadline?" User analytics show a 40% conversation abandonment rate after these multi-question responses. What's the most effective way to reduce friction while appropriately handling ambiguity?

> Trợ lý hội thoại của bạn thường tạo ra nhiều câu hỏi làm rõ khi người dùng đưa ra các yêu cầu mơ hồ. Khi người dùng hỏi "Can you help me with the report?", trợ lý phản hồi: "I'd be happy to help! Could you tell me: 1) Which report? 2) What kind of help—drafting, reviewing, or formatting? 3) What's your deadline?" Phân tích người dùng cho thấy tỷ lệ bỏ dở hội thoại là 40% sau các phản hồi nhiều câu hỏi như vậy. Cách hiệu quả nhất để giảm bớt sự cản trở đồng thời vẫn xử lý sự mơ hồ một cách phù hợp là gì?

- A. Limit the assistant to one clarifying question per turn, using conversation history to accumulate answers over multiple exchanges rather than requesting everything upfront.
- B. Add a preprocessing step using a smaller model to classify request ambiguity on a 1-5 scale, routing high-ambiguity requests to a clarification dialog and low-ambiguity requests directly to the assistant.
- **C. Modify the system prompt to instruct the assistant to make reasonable assumptions from available context, state those assumptions explicitly, and offer to adjust if the interpretation is wrong.** ✅
- D. Create a lookup table of common request patterns with predefined default interpretations, having the assistant respond with those defaults without stating the assumptions made.

**Đáp án đúng: C**

_Mẹo: Hỏi làm rõ nhiều câu khiến người dùng bỏ cuộc → chỉnh system prompt để đưa giả định hợp lý từ context, nêu rõ giả định và mời điều chỉnh nếu sai._

## Câu 102 (ID t1q102) - _Chọn 1_

You need to add a date validation check ensuring event dates are in the future. This requires adding a conditional statement to one existing function in a single file. What is the most appropriate approach?

> Bạn cần thêm một bước kiểm tra xác thực ngày để đảm bảo ngày của sự kiện nằm trong tương lai. Việc này đòi hỏi thêm một câu lệnh điều kiện vào một hàm hiện có trong một tệp duy nhất. Cách tiếp cận phù hợp nhất là gì?

- **A. Use direct execution to make the change** ✅
- B. Start with extended thinking mode enabled to ensure thorough reasoning about the validation logic
- C. Enter plan mode to analyze how the validation might impact other parts of the reservation flow
- D. Enter plan mode first to create a detailed implementation strategy before making the change

**Đáp án đúng: A**

_Mẹo: Thay đổi nhỏ, phạm vi rõ (một hàm, một file) → thực thi trực tiếp; plan mode và khám phá dành cho thay đổi lớn, nhiều file hoặc chưa rõ hướng._

## Câu 103 (ID t1q103) - _Chọn 1_

Your team's CLAUDE.md includes a rule: "Use 4-space indentation and always run Prettier formatting." Despite this, code reviews reveal that roughly 30% of files Claude Code generates use inconsistent formatting — sometimes 2-space indentation, sometimes missing trailing commas. Adding emphasis ("IMPORTANT: You MUST use Prettier formatting") reduces violations to about 15%, but doesn't eliminate them. What is the most effective way to ensure all generated code is consistently formatted?

> CLAUDE.md của nhóm bạn có một quy tắc: "Use 4-space indentation and always run Prettier formatting." Mặc dù vậy, các lần review mã cho thấy khoảng 30% số tệp Claude Code tạo ra có định dạng không nhất quán — đôi khi thụt lề 2 dấu cách, đôi khi thiếu dấu phẩy cuối. Thêm nhấn mạnh ("IMPORTANT: You MUST use Prettier formatting") giảm vi phạm xuống còn khoảng 15%, nhưng không loại bỏ hoàn toàn. Cách hiệu quả nhất để đảm bảo toàn bộ mã được tạo ra có định dạng nhất quán là gì?

- A. Split the formatting rules into path-scoped .claude/rules/ files that load when Claude works on matching file types.
- **B. Configure a Post ToolUse hook with an Edit|Write matcher that automatically runs Prettier on each file Claude modifies.** ✅
- C. Add a Stop hook with a prompt-based check that evaluates whether generated code follows formatting standards and prompts Claude to fix violations.
- D. Extract the formatting rules into a dedicated skill that Claude loads automatically when generating code, with more detailed examples of correct formatting.

**Đáp án đúng: B**

_Mẹo: Quy tắc định dạng cần tuân thủ tuyệt đối mà CLAUDE.md/nhấn mạnh vẫn lỗi → chọn hook (PostToolUse với matcher Edit|Write chạy formatter); deterministic hơn chỉ dặn trong prompt._

## Câu 104 (ID t1q104) - _Chọn 1_

You're implementing a caching layer for API responses to speed up the /products endpoint. You have a rough idea—Redis with a 5-minute TTL—but you're new to production caching and aren't sure what other considerations a robust implementation requires. What's the most effective way to start your iterative workflow?

> Bạn đang triển khai một lớp cache cho các phản hồi API để tăng tốc endpoint /products. Bạn có một ý tưởng sơ bộ — Redis với TTL 5 phút — nhưng bạn mới làm quen với caching ở môi trường production và không chắc một bản triển khai vững chắc còn cần cân nhắc những gì khác. Cách hiệu quả nhất để bắt đầu quy trình lặp của bạn là gì?

- A. Start with a minimal request: "Add Redis caching to/products with 5-minute TTL." Add features and fix issues through follow-up prompts as problems surface during testing.
- B. Write a specification with your known requirements and "TBD" markers for uncertain areas, having Claude propose solutions for each TBD as it implements.
- **C. Ask Claude to interview you about the caching requirements before implementing, surfacing considerations like invalidation strategies, cache layers, consistency guarantees, and failure modes.** ✅
- D. Use plan mode to analyze the current/products endpoint implementation, then provide your caching requirements once Claude explains how the existing code is structured.

**Đáp án đúng: C**

_Mẹo: Người dùng mới với lĩnh vực chưa nắm hết yêu cầu → bắt đầu bằng việc nhờ Claude phỏng vấn để lộ các cân nhắc còn thiếu trước khi triển khai, thay vì code ngay._

## Câu 105 (ID t1q105) - _Chọn 1_

You've asked Claude to write a data migration script, but the initial output doesn't correctly handle records with null values in required fields. What's the most effective way to iterate toward a working solution?

> Bạn đã yêu cầu Claude viết một script migration dữ liệu, nhưng đầu ra ban đầu không xử lý đúng các bản ghi có giá trị null trong các trường bắt buộc. Cách hiệu quả nhất để lặp dần tới một giải pháp hoạt động được là gì?

- A. Manually edit the generated code to fix the null handling, then continue working with Claude on other parts.
- **B. Provide a test case with example input containing null values and the expected output, then ask Claude to fix it.** ✅
- C. Describe the null value problem in detail and ask Claude to regenerate the entire script with improved edge case handling.
- D. Add "think harder about edge cases" to your prompt and request a complete rewrite of the migration logic.

**Đáp án đúng: B**

_Mẹo: Output sai ở một trường hợp cụ thể → đưa test case với input mẫu và output mong đợi rồi yêu cầu sửa; ví dụ cụ thể rõ hơn mô tả chung chung._

## Câu 106 (ID t1q106) - _Chọn 1_

Production monitoring shows the research phase takes longer than expected. Analysis reveals the coordinator invokes the web search subagent, then invokes the document analysis subagent and waits again. These tasks are independent—neither requires the other's output. What is the most effective way to run these subagents concurrently?

> Giám sát production cho thấy giai đoạn nghiên cứu mất nhiều thời gian hơn dự kiến. Phân tích cho thấy coordinator gọi subagent tìm kiếm web, rồi gọi subagent phân tích tài liệu và lại chờ. Các tác vụ này độc lập — cái nào cũng không cần đầu ra của cái kia. Cách hiệu quả nhất để chạy các subagent này đồng thời là gì?

- A. Create an async orchestration layer outside the agent that spawns parallel threads, each running a separate coordinator.
- B. Switch both subagents to use a Haiku-tier model instead of Sonnet to reduce their individual execution time.
- **C. Structure the coordinator to emit both Task tool calls (for web search and document analysis) in a single response message.** ✅
- D. Add detailed instructions to the coordinator's system prompt explaining the performance benefits of parallel execution at the same time.

**Đáp án đúng: C**

_Mẹo: Hai subagent độc lập đang chạy tuần tự → coordinator phát nhiều Task tool call trong cùng một response để chạy song song; chỉ tuần tự khi có phụ thuộc._

## Câu 107 (ID t1q107) - _Chọn 1_

Your automated review calls the Claude API for each PR, using tool_use with a report_findings tool that returns a JSON array of finding objects (each with file_path, line_number, severity, category, and description). During testing on a large PR touching 30+ files, the response hits the max_tokens limit and the output is truncated mid-JSON, causing your pipeline's parser to fail. What is the most effective way to handle this?

> Hệ thống review tự động của bạn gọi Claude API cho mỗi PR, dùng tool_use với một công cụ report_findings trả về một mảng JSON các đối tượng phát hiện (mỗi đối tượng có file_path, line_number, severity, category và description). Trong lúc thử nghiệm trên một PR lớn chạm tới hơn 30 tệp, phản hồi chạm giới hạn max_tokens và đầu ra bị cắt cụt giữa chừng trong JSON, khiến trình phân tích cú pháp của pipeline bị lỗi. Cách hiệu quả nhất để xử lý việc này là gì?

- A. Switch from tool_use to prompting Claude to return findings as a markdown list.
- B. Increase max_tokens to the model's maximum and instruct Claude to keep finding descriptions under 50 words each.
- **C. Split the review into multiple API calls that each analyze a subset of the changed files, then merge the resulting findings arrays.** ✅
- D. Add retry logic that detects truncated JSON and re-sends the request with instructions to report only critical and high severity findings.

**Đáp án đúng: C**

_Mẹo: Output bị cắt do max_tokens với đầu vào lớn → chia input thành nhiều call, mỗi call một phần rồi gộp kết quả; chỉ tăng giới hạn hay yêu cầu ngắn lại thì không bền vững._

## Câu 108 (ID t1q108) - _Chọn 1_

An engineer sees an unfamiliar error message "SYNC_CONFLICT: entity version mismatch detected" in production logs but doesn't know which of the 12 services in the codebase generates it. They ask the agent to help locate the source code. What exploration approach will most efficiently find the responsible code?

> Một kỹ sư thấy một thông báo lỗi lạ "SYNC_CONFLICT: entity version mismatch detected" trong nhật ký production nhưng không biết service nào trong 12 service của codebase sinh ra nó. Họ nhờ agent giúp xác định mã nguồn. Cách khám phá nào sẽ tìm ra mã chịu trách nhiệm hiệu quả nhất?

- **A. Use Grep to search for distinctive text from the error message (like "SYNC_CONFLICT" or "entity version mismatch"), then Read the matching files to understand context.** ✅
- B. Use Grep to find all files that import the project's error handling module, then Read those files to locate custom error definitions.
- C. Use Glob to find files in directories commonly associated with error handling (such as errors/, exceptions/, or handlers/) across services, then Read each matching file.
- D. Read the project's README and service configuration files to understand the architecture, then systematically Read source files in service directory.

**Đáp án đúng: A**

_Mẹo: Tìm nơi sinh ra một chuỗi lỗi cụ thể → Grep chuỗi đặc trưng rồi Read file khớp; đọc toàn bộ hay duyệt từng service kém hiệu quả._

## Câu 109 (ID t1q109) - _Chọn 1_

An engineer asks your agent to add comprehensive tests to a legacy codebase with 200 files and minimal existing test coverage. The engineer hasn't specified which modules to prioritize. How should the agent decompose this open-ended task?

> Một kỹ sư yêu cầu agent của bạn bổ sung các bài kiểm thử toàn diện cho một codebase cũ gồm 200 tệp và độ bao phủ kiểm thử hiện có rất thấp. Kỹ sư này không chỉ định module nào cần ưu tiên. Agent nên phân rã tác vụ mở này như thế nào?

- A. Systematically read all 200 files to create a complete function inventory before writing any tests, ensuring the testing plan accounts for every function before beginning.
- B. Create a fixed testing schedule upfront based on directory structure, allocating equal effort to each top-level directory regardless of code complexity or business importance.
- **C. Use Glob and Grep to map codebase structure, identify heavily-coupled modules, create a prioritized plan for high-impact areas, and revise as dependencies are discovered.** ✅
- D. Start writing tests for the first module alphabetically, using test failures and imports to discover related files organically.

**Đáp án đúng: C**

_Mẹo: Tác vụ mở, chưa rõ ưu tiên trên codebase lớn → khám phá cấu trúc bằng Glob/Grep, lập kế hoạch ưu tiên theo tác động và điều chỉnh khi phát hiện phụ thuộc._

## Câu 110 (ID t1q110) - _Chọn 1_

Your productivity agent connects to three MCP servers: an issue tracker (search_issues, get_issue, create_comment), a documentation wiki (search_docs, get_page, list_spaces), and a database explorer (run_query, get_schema, list_databases). When engineers ask cross-system questions like "What database tables are affected by the authentication refactor in PROJ-1234?", monitoring shows the agent makes 8-10 sequential tool calls, frequently issues exploratory calls because it lacks visibility into what content each server contains, and exhausts context space before completing complex investigations. What architectural change best leverages MCP capabilities to address these issues?

> Agent năng suất của bạn kết nối với ba MCP server: một issue tracker (search_issues, get_issue, create_comment), một wiki tài liệu (search_docs, get_page, list_spaces) và một trình khám phá cơ sở dữ liệu (run_query, get_schema, list_databases). Khi các kỹ sư đặt câu hỏi liên hệ thống như "Những bảng cơ sở dữ liệu nào bị ảnh hưởng bởi việc tái cấu trúc xác thực trong PROJ-1234?", hệ thống giám sát cho thấy agent thực hiện 8-10 lệnh gọi công cụ tuần tự, thường xuyên đưa ra các lệnh gọi thăm dò vì không biết mỗi server chứa nội dung gì, và cạn kiệt không gian ngữ cảnh trước khi hoàn tất các cuộc điều tra phức tạp. Thay đổi kiến trúc nào tận dụng tốt nhất các khả năng của MCP để giải quyết những vấn đề này?

- A. Consolidate all three servers into a unified MCP server with cross-referencing capabilities
- **B. Expose each server's content catalog as MCP resources—issue summaries, documentation hierarchy, database schemas** ✅
- C. Add an orchestrator that routes questions to a single server based on keywords
- D. Add a prepare_investigation tool to each server that accepts a natural language question and returns relevant content summaries

**Đáp án đúng: B**

_Mẹo: Agent gọi thăm dò nhiều vì không biết server có gì → phơi bày catalog nội dung dưới dạng MCP resources để agent có cái nhìn tổng quan, giảm tool call mò mẫm._

## Câu 111 (ID t1q111) - _Chọn 1_

The synthesis agent completes its initial pass but flags that three key research questions remain unanswered because the web search and document analysis agents didn't find relevant information on those specific subtopics. The coordinator currently proceeds directly to report generation, producing reports with incomplete coverage. What change would most effectively improve research completeness?

> Agent tổng hợp (synthesis agent) hoàn tất lượt đầu tiên nhưng đánh dấu rằng ba câu hỏi nghiên cứu chính vẫn chưa được trả lời vì các agent tìm kiếm web và phân tích tài liệu không tìm thấy thông tin liên quan về những chủ đề phụ cụ thể đó. Hiện tại coordinator tiến thẳng đến bước tạo báo cáo, dẫn đến các báo cáo có độ bao phủ không đầy đủ. Thay đổi nào sẽ cải thiện hiệu quả nhất mức độ đầy đủ của nghiên cứu?

- A. Have the report generation agent note which research questions couldn't be answered, so users understand the limitations of the final output.
- B. Give the synthesis agent direct access to web search tools so it can autonomously fill knowledge gaps without returning control to the coordinator.
- **C. Have the coordinator evaluate synthesis output for gaps, then re-delegate to web search and document analysis with targeted queries before Invoking synthesis again.** ✅
- D. Increase the initial breadth of queries sent to web search and document analysis to reduce the probability of missing relevant information.

**Đáp án đúng: C**

_Mẹo: Báo cáo thiếu do coordinator không kiểm tra khoảng trống → coordinator đánh giá output tổng hợp, ủy quyền lại cho subagent bằng truy vấn nhắm đích rồi mới tổng hợp lại._

## Câu 112 (ID t1q112) - _Chọn 1_

Your documents (query) tool returns results as "Found 3 documents: Q2 Budget Proposal, Q2 Budget Forecast, Annual Review". You want the agent to document (4, multi) and doc (24, multi). What return format would best enable these multi-step workflows?

> Công cụ documents (query) của bạn trả về kết quả dưới dạng "Found 3 documents: Q2 Budget Proposal, Q2 Budget Forecast, Annual Review". Bạn muốn agent document (4, multi) và doc (24, multi).  Định dạng trả về nào sẽ hỗ trợ tốt nhất các quy trình nhiều bước này?

- **A. Structured data containing document IDs and metadata for each result.** ✅
- B. URLs that users can click to open the document in their browser.
- C. More detailed human-readable descriptions including the size and authors.
- D. A JSON array of document titles extracted from the search results.

**Đáp án đúng: A**

_Mẹo: Tool cần phục vụ workflow nhiều bước → trả dữ liệu có cấu trúc kèm ID và metadata để dùng tiếp ở bước sau; văn bản tự do khó dùng làm đầu vào cho tool khác._

## Câu 113 (ID t1q113) - _Chọn 1_

Your agent has access to 50+ specialized API connectors for different external services. As the connector library grew, tool selection accuracy dropped to 58%. You design a search_connectors(description) tool that finds matching connectors, but in testing agents frequently skip searching and call connectors directly (often incorrectly), or search select wrong connectors from the filtered results. How should you design the tool composition pattern to address both issues?

> Agent của bạn có quyền truy cập hơn 50 connector API chuyên biệt cho các dịch vụ bên ngoài khác nhau. Khi thư viện connector lớn dần, độ chính xác chọn công cụ giảm xuống 58%. Bạn thiết kế một công cụ search_connectors(description) để tìm các connector phù hợp, nhưng trong quá trình kiểm thử, các agent thường bỏ qua việc tìm kiếm và gọi trực tiếp các connector (thường không chính xác), hoặc tìm kiếm rồi chọn sai connector từ các kết quả đã lọc. Bạn nên thiết kế mẫu kết hợp công cụ như thế nào để giải quyết cả hai vấn đề?

- A. Enhance all connector descriptions with detailed usage samples, edge cases, and input requirements. Add few-shot examples showing the correct search-then-use workflow.
- B. Design a find_and_execute(description, params) composite tool that searches and immediately executes the best matching connector.
- C. Design connectors with built-in compatibility validation that return descriptive errors for mismatched requests.
- **D. Design search_connectors to dynamically add matched connectors to the agent's available tools. Connectors start unavailable and persist once discovered.** ✅

**Đáp án đúng: D**

_Mẹo: Quá nhiều tool làm chọn sai, agent bỏ qua bước tìm → thiết kế search tool tự động thêm tool khớp vào tập khả dụng; tool ban đầu ẩn nên buộc phải khám phá trước._

## Câu 114 (ID t1q114) - _Chọn 1_

Your publish article tool calls an external CMS API that occasionally returns transient errors (network timeouts, 503s) and non-transient errors (403 permission denied, 422 validation failure). Currently, every error is returned directly to the agent, which leads to the agent retrying non-transient errors and wasting turns on failures that will never succeed. How should you partition error-handling responsibility between the tool implementation and the agent?

> Công cụ đăng bài viết của bạn gọi một API CMS bên ngoài, API này thỉnh thoảng trả về các lỗi tạm thời (hết thời gian chờ mạng, 503) và các lỗi không tạm thời (403 từ chối quyền, 422 lỗi xác thực). Hiện tại, mọi lỗi đều được trả trực tiếp về cho agent, khiến agent thử lại các lỗi không tạm thời và lãng phí các lượt cho những lỗi sẽ không bao giờ thành công. Bạn nên phân chia trách nhiệm xử lý lỗi giữa phần triển khai công cụ và agent như thế nào?

- A. Surface all errors to the agent immediately with detailed context, and let the agent decide which errors to retry and how many times-keeping the tool implementation stateless and simple.
- **B. Handle transient errors (timeouts, 503s) with automatic retries inside the tool implementation, and surface non-transient errors (permission denied, validation fallures) to the agent with descriptive messages so it can take corrective action.** ✅
- C. Handle all errors inside the tool: Implement retries with exponential backoff for every error type, and only surface a failure to the agent after a fixed number of retry attempts have been exhausted.
- D. Implement a universal error handler that catches all exceptions and returns a generic "tool unavailable- try again later" message, shielding the agent from error complexity.

**Đáp án đúng: B**

_Mẹo: Lỗi tạm thời và lỗi vĩnh viễn lẫn nhau → tool tự retry lỗi tạm thời bên trong, còn lỗi vĩnh viễn trả cho agent kèm mô tả rõ để hành động khắc phục._

## Câu 115 (ID t1q115) - _Chọn 1_

Your scheduling agent uses get_available_slots(date, provider_id) to retrieve open appointment times, then book_appointment(provider_id, slot_time, patient_id) to reserve a slot. tickets show that 15% of booking attempts fall with "slot no longer available" because another user booked the slot between the availability check and the booking call. How should you refactor these tools?

> Agent lập lịch của bạn dùng get_available_slots(date, provider_id) để lấy các khung giờ hẹn còn trống, sau đó dùng book_appointment(provider_id, slot_time, patient_id) để đặt một khung giờ. Các ticket cho thấy 15% lần đặt lịch thất bại với thông báo "slot no longer available" vì một người dùng khác đã đặt khung giờ đó giữa lúc kiểm tra tình trạng trống và lúc gọi đặt lịch. Bạn nên tái cấu trúc các công cụ này như thế nào?

- **A. Combine both tools into a single find_and_book_appointment that atomically checks availability and books, returning either the confirmed booking or available alternatives.** ✅
- B. Add a hold_slot(provider_id, slot_time) tool that creates a 60 second temporary reservation, requiring the agent to call it between checking availability and booking.
- C. Modify book_appointment to return detailed failure information including currently available alternative slots when the requested slot is unavailable, enabling the agent to retry with a different time.
- D. Keep both tools but add retry logic to the agent's system prompt, instructing it to call get_available_slots again and select a different time if booking fails.

**Đáp án đúng: A**

_Mẹo: Race condition giữa kiểm tra rồi hành động (check-then-act) → gộp thành một tool atomic vừa kiểm tra vừa thực hiện, trả kết quả hoặc phương án thay thế._

## Câu 116 (ID t1q116) - _Chọn 1_

Production monitoring shows your search_catalog tool fails 12% of the time: 8% are network timeouts that succeed when immediately retried, while 4% are query syntax errors from malformed user-provided filters that never succeed regardless of retry attempts. Currently, both error types are returned to the agent identically, causing it to waste turns retrying syntax errors and telling users to "try again later" for timeouts. How should you modify the tool's error handling?

> Giám sát trên môi trường production cho thấy công cụ search_catalog của bạn lỗi 12% số lần: 8% là hết thời gian chờ mạng và sẽ thành công nếu thử lại ngay lập tức, còn 4% là lỗi cú pháp truy vấn do các bộ lọc người dùng cung cấp bị sai định dạng, không bao giờ thành công dù thử lại bao nhiêu lần. Hiện tại, cả hai loại lỗi đều được trả về cho agent như nhau, khiến nó lãng phí các lượt thử lại các lỗi cú pháp và bảo người dùng "hãy thử lại sau" đối với các lỗi hết thời gian chờ. Bạn nên sửa đổi cách xử lý lỗi của công cụ như thế nào?

- A. Return all errors with a retryable boolean flag and error type details.
- **B. Implement automatic retry with backoff for network timeouts inside the tool; return syntax errors immediately with parameter validation details.** ✅
- C. Apply exponential backoff retry logic to all errors uniformly, returning a generic "service temporarily unavailable" message after max retries are exhausted.
- D. Add few-shot examples to your system prompt demonstrating how to distinguish network errors from syntax errors and handle each case appropriately.

**Đáp án đúng: B**

_Mẹo: Lỗi timeout có thể retry, lỗi cú pháp thì không → tool tự retry với backoff cho lỗi tạm thời; lỗi cú pháp trả ngay kèm chi tiết validation tham số._

## Câu 117 (ID t1q117) - _Chọn 1_

Your document extraction tool uses ML models to extract invoice fields (vendor, amount, date). The models return confidence scores (0.0-1.0) for each extracted field. In production, you observe: (1) the agent proceeds with low-confidence extractions that are incorrect 23% of the time, and (2) the agent requests unnecessary human review for 31% of extractions that were actually correct. How should you restructure the tool's output?

> Công cụ trích xuất tài liệu của bạn dùng các mô hình ML để trích xuất các trường hóa đơn (vendor, amount, date). Các mô hình trả về điểm tin cậy (confidence score, 0.0-1.0) cho từng trường được trích xuất. Trong môi trường production, bạn quan sát thấy: (1) agent tiếp tục với các kết quả trích xuất có độ tin cậy thấp và sai 23% số lần, và (2) agent yêu cầu con người xem xét không cần thiết đối với 31% các kết quả trích xuất thực tế là đúng. Bạn nên tái cấu trúc đầu ra của công cụ như thế nào?

- **A. Return fields with confidence scores, plus a requires_review boolean computed using your tested confidence thresholds, along with a review_reasons array explaining which fields triggered review.** ✅
- B. Return fields organized into verified and needs_verification objects based on confidence thresholds.
- C. Return fields with their raw confidence scores and add detailed few-shot examples to your system prompt demonstrating how to interpret different confidence ranges and when to request human review.
- D. Compute an aggregate extraction quality score across all fields and return it alongside the extracted values. Include a text summary describing the overall extraction reliability.

**Đáp án đúng: A**

_Mẹo: Agent tự diễn giải confidence score kém → tool trả điểm cùng cờ requires_review tính theo ngưỡng đã kiểm thử và review_reasons; đặt quyết định vào logic của tool, không ở agent._

## Câu 118 (ID t1q118) - _Chọn 1_

Your agent includes an update_game_score tool that accepts game_date (string), home_team (string), and away_team (string) parameters. Production logs reveal recurring issues: the agent uses team nicknames instead of official names, applies inconsistent date formats, and selects the wrong game when teams have rematches in the same season. What tool interface change would effectively prevent these errors?

> Agent của bạn có một công cụ update_game_score nhận các tham số game_date (string), home_team (string) và away_team (string). Nhật ký production cho thấy các vấn đề lặp lại: agent dùng biệt danh của đội thay vì tên chính thức, áp dụng các định dạng ngày không nhất quán, và chọn sai trận đấu khi các đội có các trận tái đấu trong cùng một mùa giải. Thay đổi giao diện công cụ nào sẽ ngăn chặn hiệu quả các lỗi này?

- A. Add a season parameter to disambiguate rematches, and add a confirm_before_update flag that returns the resolved game details for the agent to verify before the score is committed.
- B. Add enum constraints listing valid team names for both team parameters, and add a regex pattern enforcing ISO 8601 format for the date parameter.
- C. Add detailed examples to the tool description showing the required date format and complete list of official team names.
- **D. Replace the three parameters with a single game_id parameter and a separate search_games lookup tool that returns matching game IDs.** ✅

**Đáp án đúng: D**

_Mẹo: Tham số dạng chuỗi tự do dễ sai và mơ hồ → thay bằng định danh duy nhất (ID) và thêm tool search tra cứu ID; giảm chỗ cho model đoán định dạng._

## Câu 119 (ID t1q119) - _Chọn 1_

You've configured the system so that all four subagents have access to the complete set of 18 tools. During testing, agents frequently call tools outside their specialization—the synthesis agent attempts web searches, and the report generator tries to analyze documents. What is the primary cause of this poor tool selection behavior?

> Bạn đã cấu hình hệ thống sao cho cả bốn subagent đều có quyền truy cập toàn bộ 18 công cụ. Trong quá trình kiểm thử, các agent thường xuyên gọi các công cụ ngoài chuyên môn của chúng—agent tổng hợp cố gắng tìm kiếm web, còn agent tạo báo cáo cố gắng phân tích tài liệu. Nguyên nhân chính của hành vi chọn công cụ kém này là gì?

- A. The coordinator cannot track which capabilities each subagent has, leading to misrouted tasks.
- B. The agents' role descriptions in their system prompts conflict with having access to tools outside that role.
- **C. Choosing from 18 tools instead of 4-5 relevant ones increases decision complexity beyond reliable selection thresholds.** ✅
- D. The tool definitions consume too much context window space, leaving insufficient room for task content.

**Đáp án đúng: C**

_Mẹo: Subagent gọi tool ngoài chuyên môn → nguyên nhân là quá nhiều tool làm tăng độ phức tạp chọn lựa; chỉ cấp tập tool liên quan (khoảng 4-5) cho từng subagent._

## Câu 120 (ID t1q120) - _Chọn 1_

You've documented API error handling conventions in a CLAUDE.md file at your project root, specifying that endpoint handlers should use a custom ApiError class. After several sessions, you notice Claude Code sometimes follows these conventions and sometimes uses generic try/catch blocks with string messages. The inconsistency appears random across different coding sessions. What's the most efficient first diagnostic step?

> Bạn đã ghi lại các quy ước xử lý lỗi API trong tệp CLAUDE.md ở thư mục gốc của dự án, quy định rằng các endpoint handler nên dùng một lớp ApiError tùy chỉnh. Sau vài phiên làm việc, bạn nhận thấy Claude Code đôi khi tuân theo các quy ước này và đôi khi lại dùng các khối try/catch chung với thông báo dạng chuỗi. Sự không nhất quán này dường như ngẫu nhiên giữa các phiên lập trình khác nhau. Bước chẩn đoán đầu tiên hiệu quả nhất là gì?

- **A. Run /memory to check which memory files are loaded and verify your CLAUDE.md is included.** ✅
- B. Create path-specific rules in claude/rules/handlers.md with YAML frontmatter scoping the error handling instructions to your API handler files.
- C. Add more detailed code examples to your CLAUDE.md showing the exact ApiError usage pattern for different endpoint types.
- D. Search for conflicting instructions in ~/.claude/CLAUDE.md or ~/.claude/rules/ that might override your project conventions.

**Đáp án đúng: A**

_Mẹo: Hành vi theo CLAUDE.md lúc có lúc không → bước chẩn đoán đầu tiên là chạy /memory kiểm tra file nào đã được nạp, trước khi sửa nội dung hay thêm cơ chế._

## Câu 121 (ID t1q121) - _Chọn 1_

Your CI pipeline performs security-focused code reviews on approximately 50 PRs daily, currently costing $150/day using the synchronous API. Reviews are non-blocking—developers merge after tests pass and address findings in follow-up commits. You're evaluating the Message Batches API for its 50% cost reduction. What factor most determines whether batch processing is appropriate for this use case?

> Pipeline CI của bạn thực hiện đánh giá mã tập trung vào bảo mật cho khoảng 50 PR mỗi ngày, hiện tốn $150/ngày khi dùng API đồng bộ. Các đánh giá này không chặn (non-blocking)—các lập trình viên merge sau khi các bài kiểm thử đạt và xử lý các phát hiện trong các commit tiếp theo. Bạn đang cân nhắc Message Batches API vì mức giảm chi phí 50%. Yếu tố nào quyết định nhiều nhất việc xử lý theo lô (batch) có phù hợp với trường hợp sử dụng này hay không?

- A. Whether you can structure each review as a single request without multi-turn refinement.
- B. Whether your result processing can handle reviews arriving in a different order than submitted.
- C. Whether reducing per-review latency from 30-60 seconds to near-instant matters for your workflow.
- **D. Whether review feedback arriving up to 24 hours after PR creation remains actionable.** ✅

**Đáp án đúng: D**

_Mẹo: Chọn Batches API (rẻ 50%, không đồng bộ, tới 24h) → yếu tố quyết định là kết quả trễ có còn hữu ích không; chỉ dùng cho việc không chặn và không cần phản hồi tức thì._

## Câu 122 (ID t1q122) - _Chọn 1_

After a 40-minute session helping plan a dinner party, the conversation has grown to 78,000 tokens. The history includes: (1) the user mentioning a guest has a severe shellfish allergy, (2) measurements for scaling recipes to 8 servings, (3) the user's clarification that "room temperature butter" means 68°F in their kitchen, and (4) general back-and-forth about meal timing and presentation. You need to implement context management before the window limit is reached. What approach best balances information preservation with token reduction?

> Sau phiên làm việc 40 phút giúp lên kế hoạch cho một bữa tiệc tối, cuộc hội thoại đã lên tới 78,000 token. Lịch sử bao gồm: (1) người dùng đề cập một vị khách bị dị ứng nặng với hải sản có vỏ, (2) các số đo để điều chỉnh công thức cho 8 phần ăn, (3) lời làm rõ của người dùng rằng "bơ ở nhiệt độ phòng" nghĩa là 68°F trong bếp của họ, và (4) các trao đổi chung về thời gian bữa ăn và cách trình bày. Bạn cần triển khai quản lý ngữ cảnh trước khi chạm giới hạn của cửa sổ. Cách tiếp cận nào cân bằng tốt nhất giữa việc giữ lại thông tin và giảm token?

- A. Store the full conversation externally and use semantic search to retrieve relevant portions for each turn, loading only matching segments into context.
- B. Implement a sliding window retaining only the most recent 20,000 tokens relying on users to re-state important information when relevant.
- C. Summarize the entire conversation history into a concise summary capturing main topics discussed, then append new messages going forward.
- **D. Extract critical structured data (allergies, serving counts, user-defined terms) into a compact reference section, summarize general discussion, and retain recent exchanges verbatim.** ✅

**Đáp án đúng: D**

_Mẹo: Cần giảm token mà không mất thông tin sống còn → trích dữ liệu quan trọng (dị ứng, số liệu, định nghĩa) vào mục tham chiếu có cấu trúc, tóm tắt phần chung, giữ nguyên văn lượt gần đây._

## Câu 123 (ID t1q123) - _Chọn 1_

Your resource allocation tool returns a simple acknowledgment message after provisioning is requested. Users frequently approve allocations and immediately ask "how much did that cost?" or "which project was that?" - indicating they confirmed without understanding the request. What tool design change would most effectively address this?

> Công cụ cấp phát tài nguyên của bạn trả về một thông báo xác nhận đơn giản sau khi yêu cầu cấp phát được đưa ra. Người dùng thường phê duyệt các yêu cầu cấp phát rồi ngay lập tức hỏi "chi phí bao nhiêu?" hoặc "đó là dự án nào?" - cho thấy họ đã xác nhận mà không hiểu yêu cầu. Thay đổi thiết kế công cụ nào sẽ giải quyết hiệu quả nhất vấn đề này?

- **A. Return structured data including cost estimate, target project, resource specifications, and impact summary in the tool response** ✅
- B. Implement a 60-second hold before execution completes, allowing users time to review pending allocations and cancel if needed
- C. Add a user_acknowledged: boolean parameter that must be set true, with instructions for the agent to only set it after the user explicitly confirms they reviewed the details
- D. Add a detail_level parameter with options "minimal" or "comprehensive" that controls how much context the agent presents in confirmations

**Đáp án đúng: A**

_Mẹo: Người dùng xác nhận mà không hiểu hành động → tool trả dữ liệu có cấu trúc giàu thông tin (chi phí, đích, thông số, tác động) thay vì chỉ thông báo xác nhận chung chung._

## Câu 124 (ID t1q124) - _Chọn 1_

Your search products tool queries an external catalog API that returns paginated results (50 items per request). Production logs show queries frequently match 200+ products, and the design that auto-fetches all pages causes 15-20 second delays. How should you redesign the pagination handling?

> Công cụ tìm kiếm sản phẩm của bạn truy vấn một API danh mục bên ngoài trả về kết quả được phân trang (50 mục mỗi yêu cầu). Nhật ký production cho thấy các truy vấn thường khớp hơn 200 sản phẩm, và thiết kế tự động lấy tất cả các trang gây ra độ trễ 15-20 giây. Bạn nên thiết kế lại việc xử lý phân trang như thế nào?

- **A. Return the first page with total match count and cursor for additional pages.** ✅
- B. Implement server-side relevance ranking and return only the top 50 most relevant items.
- C. Create separate search products and fetch more results tools for pagination.
- D. Add a max pages parameter (default: 2) that controls how many pages are fetched internally.

**Đáp án đúng: A**

_Mẹo: Kết quả phân trang lớn gây chậm → trả trang đầu cùng tổng số và cursor cho trang tiếp theo; không auto-fetch toàn bộ, để agent chủ động lấy thêm khi cần._

## Câu 125 (ID t1q125) - _Chọn 1_

Your MCP server implements a check_availability tool that queries an external calendar API. During testing, you encounter three error conditions: (1) the tool is called with a malformed request, missing the required user_email parameter (2) the calendar API returns a 404 because the specified user doesn't exist in the calendar system (3) the calendar API returns a 503 because the service is temporarily unavailable. How should each error be reported according to MCP's error handling design?

> MCP server của bạn triển khai một công cụ check_availability truy vấn một API lịch bên ngoài. Trong quá trình kiểm thử, bạn gặp ba tình huống lỗi: (1) công cụ được gọi với yêu cầu sai định dạng, thiếu tham số bắt buộc user_email (2) API lịch trả về 404 vì người dùng được chỉ định không tồn tại trong hệ thống lịch (3) API lịch trả về 503 vì dịch vụ tạm thời không khả dụng. Mỗi lỗi nên được báo cáo như thế nào theo thiết kế xử lý lỗi của MCP?

- **A. Report error 1 as a JSON-RPC protocol error, report errors 2 and 3 as tool results with isError: true** ✅
- B. Report errors 1 and 2 as JSON-RPC protocol errors, report error 3 as a tool result with isError: true
- C. Report all three as tool results with isError: true
- D. Report all three as JSON-RPC protocol errors.

**Đáp án đúng: A**

_Mẹo: Phân loại lỗi MCP → request sai cấu trúc là lỗi giao thức JSON-RPC; lỗi trong quá trình thực thi tool (404, 503) trả như tool result với isError: true._

## Câu 126 (ID t1q126) - _Chọn 1_

Your system has been running for 3 weeks and human reviewers have corrected 847 extractions. Analysis reveals a recurring pattern: when recipes use informal measurements like "a handful" or "a splash," the model either invents specific amounts or leaves fields empty—accounting for 23% of all corrections. How should you use this feedback to improve extraction accuracy?

> Hệ thống của bạn đã chạy được 3 tuần và những người đánh giá là con người đã sửa 847 kết quả trích xuất. Phân tích cho thấy một mẫu lặp lại: khi các công thức dùng các đơn vị đo không chính thức như "a handful" hoặc "a splash", mô hình hoặc bịa ra các lượng cụ thể hoặc để trống các trường—chiếm 23% tổng số lần sửa. Bạn nên dùng phản hồi này như thế nào để cải thiện độ chính xác của việc trích xuất?

- **A. Add few-shot examples to your prompt demonstrating correct handling of informal measurements— extracting them verbatim rather than converting or omitting them.** ✅
- B. Fine-tune the model on the 847 corrected extractions.
- C. Implement a post-processing layer that uses pattern matching to detect informal measurement phrases in source text and automatically populate values when the extraction is empty.
- D. Update your JSON schema to add a "measurement_type" enum field (precise/informal).

**Đáp án đúng: A**

_Mẹo: Thấy một mẫu lỗi lặp lại trong review của con người → đưa few-shot examples minh họa cách xử lý đúng mẫu đó vào prompt; không cần fine-tuning hay hệ thống phức tạp._

## Câu 127 (ID t1q127) - _Chọn 1_

"You're the Lead Data Scientist/Engineer on a critical project. Something is not completely right with technical details or the data, and it negative impacts expected outputs. They need to independently develop both approaches to evaluation data... How do you manage this scenario?"

> "Bạn là Lead Data Scientist/Engineer của một dự án quan trọng. Có điều gì đó không hoàn toàn đúng với các chi tiết kỹ thuật hoặc dữ liệu, và nó ảnh hưởng tiêu cực đến các đầu ra mong đợi. Họ cần tự phát triển độc lập cả hai cách tiếp cận để đánh giá dữ liệu...  Bạn xử lý tình huống này như thế nào?"

- A. Export the analysis session's key findings to a file, then create two new sessions that reference this file.
- B. Continue in the original session, developing end-to-end tests first, then snapshot tests sequentially.
- **C. Resume the analysis session with fork_session enabled, creating a separate branch for each testing strategy.** ✅
- D. Start two fresh sessions, having each re-read the relevant source files before beginning.

**Đáp án đúng: C**

_Mẹo: Cần thử hai hướng độc lập từ cùng một phiên phân tích → resume session với fork_session để tạo nhánh riêng cho mỗi hướng, giữ nguyên context nền chung._

## Câu 128 (ID t1q128) - _Chọn 1_

Your automated reviewer uses a single prompt covering security issues, API design, and business logic correctness. Your evaluation suite shows strong recall findings (82%) but poor recall for business logic edge cases in quiz scoring (34%). When you add few-shot examples of logic bugs to the prompt, logic recall is 41% but API design recall drops to 68%. How should you address this trade-off to improve detection across both categories?

> Trình đánh giá tự động của bạn dùng một prompt duy nhất bao gồm các vấn đề bảo mật, thiết kế API và tính đúng đắn của logic nghiệp vụ. Bộ đánh giá của bạn cho thấy recall mạnh (82%) nhưng recall kém đối với các trường hợp biên của logic nghiệp vụ trong việc chấm điểm bài kiểm tra (34%). Khi bạn thêm các ví dụ few-shot về lỗi logic vào prompt, recall logic là 41% nhưng recall thiết kế API giảm xuống 68%.  Bạn nên giải quyết sự đánh đổi này như thế nào để cải thiện khả năng phát hiện ở cả hai nhóm?

- A. Replace the few-shot examples with a detailed checklist of specific logic edge cases to verify, such as division-by-zero in score calculation or grading thresholds.
- **B. Split the review into separate focused prompts - one for security and API design, another for business logic - each with dedicated examples, then combine findings before posting.** ✅
- C. Provide the full repository as context instead of just the changed files and surrounding code, giving the model deeper visibility into business logic.
- D. Upgrade to a more capable model tier, since its stronger reasoning will handle both concern types in a single prompt and eliminate the recall trade-off.

**Đáp án đúng: B**

_Mẹo: Một prompt đa nhiệm, thêm few-shot cho loại này làm tụt loại kia → tách thành các prompt tập trung, mỗi prompt có ví dụ riêng, rồi gộp findings trước khi đăng._

## Câu 129 (ID t1q129) - _Chọn 1_

Your code review assistant needs to analyze pull requests and provide feedback on three aspects: code style compliance, potential security issues, and documentation completeness. Each aspect requires reading files, running analysis tools, and generating a report section. The review process follows the same three-step workflow for every PR. Which task decomposition pattern is most appropriate for this workflow?

> Trợ lý đánh giá mã của bạn cần phân tích các pull request và đưa ra phản hồi về ba khía cạnh: tuân thủ phong cách mã, các vấn đề bảo mật tiềm ẩn và tính đầy đủ của tài liệu. Mỗi khía cạnh đòi hỏi đọc tệp, chạy các công cụ phân tích và tạo một phần báo cáo. Quy trình đánh giá tuân theo cùng một quy trình ba bước cho mọi PR. Mẫu phân rã tác vụ nào phù hợp nhất cho quy trình này?

- **A. Prompt chaining—break the review into sequential steps where each aspect (style, security, documentation) is analyzed separately, with outputs combined in a final synthesis step.** ✅
- B. Single comprehensive prompt—include all instructions in one prompt and let the model handle all three aspects simultaneously.
- C. Orchestrator-workers—have a central LLM analyze each PR to dynamically determine which checks are needed, then delegate to specialized worker LLMs for each identified subtask.
- D. Routing—classify each PR by type (feature, bugfix, refactor) first, then route to different review prompts optimized for that category.

**Đáp án đúng: A**

_Mẹo: Quy trình nhiều bước cố định, giống nhau cho mọi input → chọn prompt chaining tuần tự rồi tổng hợp; dùng orchestration động chỉ khi các bước không biết trước._

## Câu 130 (ID t1q130) - _Chọn 1_

After the web search and document analysis subagents complete their tasks, the coordinator needs to spawn the synthesis subagent to synthesize the findings. What is the correct approach for providing the synthesis subagent with the information it needs?

> Sau khi các subagent tìm kiếm web và phân tích tài liệu hoàn tất tác vụ, coordinator cần khởi tạo subagent tổng hợp để tổng hợp các phát hiện. Cách tiếp cận đúng để cung cấp cho subagent tổng hợp thông tin nó cần là gì?

- A. Provide the subagent with tool definitions that allow it to request outputs from other subagents via callbacks
- B. Pass reference identifiers and configure the subagent with read access to a shared memory store where other subagents deposited their results
- **C. Include the complete findings from both subagents directly in the synthesis subagent's prompt** ✅
- D. Spawn the subagent with only a brief task description, relying on automatic context inheritance from the coordinator

**Đáp án đúng: C**

_Mẹo: Subagent không tự kế thừa context của coordinator → coordinator phải đưa đầy đủ findings cần thiết trực tiếp trong prompt của subagent._

## Câu 131 (ID t1q131) - _Chọn 1_

Developer Productivity An engineer asks the agent to find all files in the monorepo that import the @company/auth package to understand how authentication is used across services. Which built-in tool is most appropriate for this task?

> Developer Productivity Một kỹ sư yêu cầu agent tìm tất cả các tệp trong monorepo import gói @company/auth để hiểu cách xác thực được sử dụng trên các dịch vụ. Công cụ tích hợp sẵn nào phù hợp nhất cho tác vụ này?

- A. Bash, to execute find . -type d -name "<i>auth</i>" and explore matching directories
- **B. Grep, to search for the import statement pattern across file contents** ✅
- C. Read, starting with package.json files to trace dependency declarations
- D. Glob, to find files with "auth" in their filename or path

**Đáp án đúng: B**

_Mẹo: Tìm file theo nội dung (import, chuỗi trong code) → dùng Grep; Glob chỉ khớp theo tên/đường dẫn file, không tìm trong nội dung._

## Câu 132 (ID t1q132) - _Chọn 1_

Your MCP server includes archive_file(file_id) and delete_file(file_id) tools. Production logs show the agent calls delete_file when users ask to "remove old backups," policy requires archiving backup files. Both tools currently have minimal descriptions: "Archives a file" and "Deletes a file." Which change most directly improves tool selection?

> MCP server của bạn có các công cụ archive_file(file_id) và delete_file(file_id). Nhật ký production cho thấy agent gọi delete_file khi người dùng yêu cầu "remove old backups", trong khi chính sách yêu cầu lưu trữ (archive) các tệp sao lưu. Cả hai công cụ hiện chỉ có mô tả tối thiểu: "Archives a file" và "Deletes a file."  Thay đổi nào cải thiện trực tiếp nhất việc chọn công cụ?

- A. Implement server-side validation that rejects delete_file calls for files tagged as backups, returning an error message suggesting archive_file.
- B. Add few-shot examples to the system prompt demonstrating that requests involving "backup" or "old" should use archive_file.
- **C. Expand tool descriptions to clarify use cases, adding guidance like "Do not use for backup files" to delete_file.** ✅
- D. Add a confirmation step that requires users to type "CONFIRM DELETE" before delete_file executes.

**Đáp án đúng: C**

_Mẹo: Agent chọn nhầm giữa tool gần giống nhau → mô tả tool là đòn bẩy trực tiếp nhất: nêu rõ trường hợp dùng và không dùng, chẳng hạn cấm dùng delete cho file backup._

## Câu 133 (ID t1q133) - _Chọn 1_

Your CRM agent's delete_contact tool handles requests like "delete the duplicate entry for Acme Corp." The database contains similarly named records (e.g., "Acme Corp," "Acme Corporation," "ACME Corp Inc."), and analytics show 8% of deletions are reversed within 24 hours due to misidentified records. Users have also complained that the current multi-step confirmation flow adds too much friction to routine cleanup tasks. Which approach most effectively reduces the error rate while maintaining workflow efficiency?

> Công cụ delete_contact của agent CRM xử lý các yêu cầu như "delete the duplicate entry for Acme Corp." Cơ sở dữ liệu chứa các bản ghi có tên tương tự (ví dụ "Acme Corp," "Acme Corporation," "ACME Corp Inc."), và phân tích cho thấy 8% lần xóa bị hoàn tác trong vòng 24 giờ do nhận diện sai bản ghi. Người dùng cũng phàn nàn rằng quy trình xác nhận nhiều bước hiện tại gây quá nhiều vướng víu cho các tác vụ dọn dẹp thường ngày. Cách tiếp cận nào giảm tỷ lệ lỗi hiệu quả nhất trong khi vẫn duy trì hiệu quả quy trình?

- A. Require users to supply the exact record ID from the CRM Interface rather than using natural language references to contact names.
- B. Implement soft-delete with a 30-day recovery window so users can undo mistakes without slowing down the deletion workflow.
- C. Deploy automated duplicate detection that identifies and merges probable duplicates, removing the need for manual deletion requests.
- **D. Present matched records with differentiating fields and require single-click confirmation of the intended target before executing deletion.** ✅

**Đáp án đúng: D**

_Mẹo: Cần giảm lỗi xóa nhầm mà không thêm nhiều friction → hiển thị các bản ghi khớp kèm trường phân biệt và yêu cầu một lần xác nhận đúng đích; không chồng thêm nhiều bước._

## Câu 134 (ID t1q134) - _Chọn 1_

Your team is extracting structured data from 50,000 legacy legal contracts under a two-week deadline. Initial testing with 500 sample documents shows 82% pass JSON schema first attempt, while the remaining 18% fall due to diverse issues—missing required fields, malformed dates, and incorrectly identified parties. Documents that fail typically need refinements targeting their specific failure modes. What's the most effective processing strategy?

> Nhóm của bạn đang trích xuất dữ liệu có cấu trúc từ 50,000 hợp đồng pháp lý cũ với thời hạn hai tuần. Kiểm thử ban đầu với 500 tài liệu mẫu cho thấy 82% đạt JSON schema ngay lần thử đầu tiên, trong khi 18% còn lại thất bại do nhiều vấn đề khác nhau—thiếu các trường bắt buộc, ngày tháng sai định dạng và xác định sai các bên. Các tài liệu thất bại thường cần các tinh chỉnh nhắm vào các kiểu lỗi cụ thể của chúng trước khi việc trích xuất thành công. Chiến lược xử lý theo lô nào tiết kiệm chi phí nhất mà vẫn đáp ứng được thời hạn?

- A. Use the real-time API for all 50,000 documents since the batch API's 24-hour processing window creates unacceptable deadline risk.
- B. Submit all 50,000 documents via batch API, then submit failed extractions in successive batches— refining prompts between each batch—until all documents pass validation.
- C. Split documents into 10 sequential batches of 5,000 each, analysing results and refining prompts between batches to improve extraction quality progressively.
- **D. Process 2,000 sample documents via real time API to identify failure patterns and refine prompts, then batch process all 50,000 with the optimized prompts.** ✅

**Đáp án đúng: D**

_Mẹo: Khối lượng lớn, có nhiều kiểu lỗi cần tinh chỉnh prompt → chạy mẫu bằng API thời gian thực để sửa prompt trước, rồi mới batch toàn bộ để tiết kiệm chi phí._

## Câu 135 (ID t1q135) - _Chọn 1_

After deploying an updated system prompt that improves response quality, users with multi-session conversations spanning several weeks report that the assistant now contradicts its earlier statements and has a noticeably different communication style. New users don't experience these issues. What's the best approach to resolve this?

> Sau khi triển khai một system prompt cập nhật giúp cải thiện chất lượng phản hồi, những người dùng có các cuộc hội thoại nhiều phiên kéo dài vài tuần báo cáo rằng trợ lý giờ đây mâu thuẫn với những gì nó đã nói trước đó và có phong cách giao tiếp khác biệt rõ rệt. Người dùng mới không gặp những vấn đề này. Cách tiếp cận tốt nhất để giải quyết vấn đề này là gì?

- A. Regenerate summaries of existing conversations using the new prompt and replace the stored histories to align past context with current behavior.
- B. Add instructions to the new system prompt directing the assistant to maintain consistency with any prior statements in the conversation history.
- C. Add a transition message when sessions resume explaining that the assistant has been updated and behavior may differ.
- **D. Version system prompts and associate each conversation with the prompt version under which it started, applying updates only to new conversations.** ✅

**Đáp án đúng: D**

_Mẹo: Đổi system prompt làm hội thoại cũ mâu thuẫn, người dùng mới không sao → đánh version system prompt, gắn mỗi hội thoại với version lúc bắt đầu, chỉ áp bản mới cho hội thoại mới._

## Câu 136 (ID t1q136) - _Chọn 1_

Evaluation shows 94% extraction accuracy on short meeting transcripts (<30 minutes) but only 68% on longer transcripts (>60 minutes) where discussions meander and key information is scattered throughout. Transcripts of both lengths fit within the model's context window. What pattern most effectively improves accuracy on complex, lengthy documents?

> Đánh giá cho thấy độ chính xác trích xuất là 94% trên các bản ghi cuộc họp ngắn (<30 phút) nhưng chỉ 68% trên các bản ghi dài hơn (>60 phút), nơi các cuộc thảo luận lan man và thông tin quan trọng nằm rải rác khắp nơi. Các bản ghi ở cả hai độ dài đều nằm gọn trong context window của mô hình. Mẫu thiết kế nào cải thiện độ chính xác hiệu quả nhất trên các tài liệu dài và phức tạp?

- A. Add few-shot examples demonstrating correct extraction from lengthy meetings with scattered Information.
- B. Upgrade to a more capable model tier for the extraction task
- **C. Split lengthy transcripts Into chunks, extract from each chunk separately, then merge and deduplicate the results.** ✅
- D. Add a pre-extraction step where the model summarizes key discussions and conclusions before performing structured extraction.

**Đáp án đúng: C**

_Mẹo: Tài liệu dài, thông tin rải rác dù vẫn vừa context window → chia thành chunk, trích xuất từng phần rồi merge và loại trùng để tăng accuracy._

## Câu 137 (ID t1q137) - _Chọn 1_

You're implementing a complex graph traversal algorithm with specific performance requirements and edge cases to handle (disconnected nodes, cycles, weighted edges). You want to structure your workflow for efficient iterative refinement with Claude. What approach will most effectively enable progressive improvement across multiple iterations?

> Bạn đang triển khai một thuật toán duyệt đồ thị phức tạp với các yêu cầu hiệu năng cụ thể và các trường hợp biên cần xử lý (các nút rời rạc, chu trình, cạnh có trọng số). Bạn muốn cấu trúc quy trình làm việc để tinh chỉnh lặp đi lặp lại hiệu quả cùng Claude. Cách tiếp cận nào sẽ giúp cải thiện tiến bộ qua nhiều vòng lặp hiệu quả nhất?

- A. Have Claude extensively research the algorithm and create a detailed implementation plan using extended thinking, then implement the complete solution based on that plan.
- **B. Write a test suite covering expected behavior, edge cases, and performance requirements before implementation. Ask Claude to write code that passes the tests, then iterate by sharing test failures with each refinement request.** ✅
- C. Provide Claude with a reference implementation from documentation, then ask it to rewrite the code to match your codebase style and add the required edge case handling, comparing outputs against the reference.
- D. Provide Claude with a detailed natural language specification of the algorithm, including all requirements and edge cases. Review each output manually and provide descriptive feedback on what behavior needs to change.

**Đáp án đúng: B**

_Mẹo: Thấy bài toán thuật toán có yêu cầu và edge case rõ ràng cần lặp nhiều vòng → chọn test-driven iteration: viết test trước, đưa lỗi test cho Claude sửa, thay vì mô tả bằng lời._

## Câu 138 (ID t1q138) - _Chọn 1_

Your infrastructure-as-code repository includes Terraform modules (/terraform/), Kubernetes manifests (/kubernetes/), and CI/CD pipeline scripts (/pipelines/). Each requires different conventions, but your single root CLAUDE.md has grown to 500+ lines. When developers work on Kubernetes files, Terraform-specific rules load into context unnecessarily, consuming tokens. What is the best approach to reorganize so only relevant guidance loads when editing specific file types?

> Kho mã infrastructure-as-code của bạn gồm các module Terraform (/terraform/), manifest Kubernetes (/kubernetes/) và các script pipeline CI/CD (/pipelines/). Mỗi phần cần các quy ước khác nhau, nhưng CLAUDE.md gốc duy nhất của bạn đã phình lên hơn 500 dòng. Khi lập trình viên làm việc với các file Kubernetes, các quy tắc riêng của Terraform bị nạp vào ngữ cảnh một cách không cần thiết, tiêu tốn token.  Cách tiếp cận tốt nhất để tổ chức lại sao cho chỉ nạp hướng dẫn liên quan khi chỉnh sửa từng loại file cụ thể là gì?

- A. Keep the root CLAUDE.md and use @path/to/import syntax to modularly include tool-specific guidance files from separate documents.
- B. Split content into subdirectory CLAUDE.md files (/terraform/CLAUDE.md, /kubernetes/CLAUDE.md), so Claude loads directory-specific guidance.
- C. Restructure the root CLAUDE.md into clearly labeled sections with headers (e.g., "## Terraform Conventions"), improving organization and readability.
- **D. Create files in .claude/rules/ with YAML frontmatter path-scoping (e.g., paths: ["terraform/**/*"]), loading rules only when editing matching files.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy CLAUDE.md phình to và rule chỉ liên quan một số loại file → tách thành .claude/rules/ có path-scoping trong frontmatter để chỉ load khi sửa file khớp._

## Câu 139 (ID t1q139) - _Chọn 1_

After expanding the agent's MCP tools with delivery-specific capabilities (check_delivery_status, contact_driver, issue_credit, apply_promo_code, update_delivery_address, reschedule_delivery), the total tool count has grown from 4 to 10. Your evaluation suite shows tool selection accuracy has dropped to 71%. Log analysis reveals the majority of errors involve the agent selecting between semantically overlapping tools- calling issue_credit when process_refund is correct, and calling check_delivery_status when lookup_order already returns the needed data. Which approach structurally eliminates the semantic overlaps that are being logged as the error source?

> Sau khi mở rộng các công cụ MCP của agent với các khả năng riêng cho giao hàng (check_delivery_status, contact_driver, issue_credit, apply_promo_code, update_delivery_address, reschedule_delivery), tổng số công cụ đã tăng từ 4 lên 10. Bộ đánh giá của bạn cho thấy độ chính xác khi chọn công cụ đã giảm xuống 71%. Phân tích log cho thấy phần lớn lỗi liên quan đến việc agent chọn giữa các công cụ trùng lặp về ngữ nghĩa - gọi issue_credit khi process_refund mới đúng, và gọi check_delivery_status khi lookup_order đã trả về dữ liệu cần thiết. Cách tiếp cận nào loại bỏ triệt để về mặt cấu trúc các điểm trùng lặp ngữ nghĩa đang được ghi nhận là nguồn gây lỗi?

- A. Split the tools across two sub-agents - a "financial resolution" agent with process_refund, issue_credit, and apply_promo_code, and a "delivery" agent with the remaining delivery tools - with a coordinator routing between them.
- **B. Consolidate semantically overlapping tools-merge issue_credit and process_refund into a single resolve_compensation tool with an optional include_tracking flag.** ✅
- C. Enable the tool search tool with defer_loading on the six new tools, keeping the original four always loaded, so the agent dynamically calls it when needed.
- D. Add few-shot examples to the system prompt demonstrating correct selection for each ambiguous tool pair, such as showing when issue_credit or process_refund is appropriate.

**Đáp án đúng: B**

_Mẹo: Thấy lỗi chọn tool do các tool trùng nghĩa → chọn gộp (consolidate) các tool chồng chéo để loại trùng lặp từ gốc, không chỉ viết thêm mô tả hay thêm ví dụ._

## Câu 140 (ID t1q140) - _Chọn 1_

After expanding the agent's MCP tools with delivery-specific capabilities [apply_promo_code, update_delivery_address, reconcile_delivery], the total tool count has grown from 1 to 7. We have observed that the agent now shows tool selection accuracy has dropped from 86% to 71%. Log analysis reveals the majority of errors involve the agent selecting between semantically overlapping tools — calling issue_credit when process_refund was correct, and calling check_delivery_status when looking order_allready_returns_the_needed_data. Which approach structurally eliminates the semantic overlap identified in the error source?

> Sau khi mở rộng các công cụ MCP của agent với các khả năng riêng cho giao hàng [apply_promo_code, update_delivery_address, reconcile_delivery], tổng số công cụ đã tăng từ 1 lên 7. Chúng tôi quan sát thấy độ chính xác khi chọn công cụ của agent hiện đã giảm từ 86% xuống 71%. Phân tích log cho thấy phần lớn lỗi liên quan đến việc agent chọn giữa các công cụ trùng lặp về ngữ nghĩa — gọi issue_credit khi process_refund mới đúng, và gọi check_delivery_status khi looking order_allready_returns_the_needed_data. Cách tiếp cận nào loại bỏ triệt để về mặt cấu trúc sự trùng lặp ngữ nghĩa đã được xác định trong nguồn gây lỗi?

- A. Add few-shot examples to the system prompt demonstrating correct selection for each ambiguous tool, such as showing when issue_credit applies versus when process_refund is appropriate.
- B. Enable the tool search tool with defer_loading on the six new tools, keeping the original two always loaded, so the agent dynamically discovers specialized tools only when needed.
- C. Split the tools across two sub-agents — a 'financial resolution' agent with issue_credit, process_refund, return_order, and apply_promo_code and a 'delivery operations' agent with the remaining delivery tools — with a coordinating routing between them.
- **D. Consolidate semantically overlapping tools – merge issue_credit and process_refund into a single handle_promotions tool with an action parameter and fold check_delivery_status into lookup_order with an optional include_tracking flag.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy log cho thấy agent nhầm giữa các tool có ngữ nghĩa chồng chéo → giải pháp cấu trúc là gộp tool trùng chức năng (dùng tham số action/flag), không phải chỉ chỉnh prompt._

## Câu 141 (ID t1q141) - _Chọn 1_

Your order management system requires tools for three distinct operations: issuing refunds (requires amount and reason), canceling orders (requires reason), and res (requires shipping address). Each operation shares an order id parameter but has different additional requirements. You notice during testing that with your current frequently omits required parameters or includes irrelevant ones. What design change will most effectively improve parameter accuracy?

> Hệ thống quản lý đơn hàng của bạn cần các công cụ cho ba thao tác riêng biệt: hoàn tiền (cần số tiền và lý do), hủy đơn hàng (cần lý do), và res (cần địa chỉ giao hàng). Mỗi thao tác có chung tham số order id nhưng có các yêu cầu bổ sung khác nhau. Trong quá trình kiểm thử, bạn nhận thấy với hiện tại của mình thường bỏ sót các tham số bắt buộc hoặc đưa vào các tham số không liên quan. Thay đổi thiết kế nào sẽ cải thiện độ chính xác của tham số hiệu quả nhất?

- A. Keep one unified tool with a nested operation object parameter whose internal structure varies by operation type, documented in the tool description.
- **B. Split into three separate tools (each defining only the parameters required for that specific operation.** ✅
- C. Keep one unified tool but add JSON Schema if-then-else conditionals to enforce that parameters like amount are required only when the operation type is "refund".
- D. Keep one unified tool with all parameters marked optional, but add few-shot examples in the system prompt showing correct parameter combinations for each operation.

**Đáp án đúng: B**

_Mẹo: Thấy một tool gộp nhiều thao tác có tham số bắt buộc khác nhau nên Claude hay thiếu hoặc thừa tham số → tách thành các tool riêng, mỗi tool chỉ có tham số của thao tác đó._

## Câu 142 (ID t1q142) - _Chọn 1_

Your fitness coaching assistant uses a system prompt with detailed conditional logic: "If the user mentions being a beginner, provide step-by-step form instructions. If they use term 'progressive overload' or 'superset', respond concisely. If they ask about injury history, always recommend consulting a physician." During evaluation, you find the assistant correct explicit expertise declarations but struggles when users don't clearly state their level-often defaulting to overly detailed responses regardless of contextual cues like technical terms. Which change to the system prompt would most directly address this failure to pick up on implicit expertise signals?

> Trợ lý huấn luyện thể hình của bạn dùng một system prompt với logic điều kiện chi tiết: "Nếu người dùng nói mình là người mới bắt đầu, hãy cung cấp hướng dẫn tư thế từng bước. Nếu họ dùng thuật ngữ 'progressive overload' hoặc 'superset', hãy trả lời ngắn gọn. Nếu họ hỏi về tiền sử chấn thương, luôn khuyên tham khảo ý kiến bác sĩ." Trong quá trình đánh giá, bạn thấy trợ lý xử lý đúng các tuyên bố trình độ rõ ràng nhưng gặp khó khi người dùng không nêu rõ trình độ của mình - thường mặc định đưa ra các câu trả lời quá chi tiết bất kể các dấu hiệu ngữ cảnh như thuật ngữ chuyên môn. Thay đổi nào đối với system prompt sẽ giải quyết trực tiếp nhất lỗi không nhận ra các tín hiệu ngầm về trình độ chuyên môn này?

- A. Implement a pre-conversation intake that asks users to rate their experience level, then inject that rating into the system prompt as context for all subsequent responses.
- B. Add more conditional branches to cover additional expertise signals, such as "If user mentions specific rep ranges or asks about periodization, treat as advanced."
- **C. Replace most conditionals with a general principle: "Adapt explanation depth to match user expertise, mirroring their terminology." Keep only the safety-critical conditional abou consultations.** ✅
- D. Add an explicit instruction for the model to ask a clarifying question about experience level whenever the user's expertise isn't immediately clear from their first message.

**Đáp án đúng: C**

_Mẹo: Thấy system prompt toàn điều kiện if-then nên bỏ sót tín hiệu ngầm → thay phần lớn bằng một nguyên tắc tổng quát, chỉ giữ điều kiện cứng cho các quy tắc an toàn._

## Câu 143 (ID t1q143) - _Chọn 1_

You're building a security scanning workflow. When engineers need to locate all occurrences of a dangerous function like eval() across a large codebase, which tool should your agent use for content search?

> Bạn đang xây dựng một quy trình quét bảo mật.  Khi các kỹ sư cần xác định mọi vị trí xuất hiện của một hàm nguy hiểm như eval() trên một codebase lớn, agent của bạn nên dùng công cụ nào để tìm kiếm nội dung?

- A. Use Bash to run ls -R | grep eval to recursively list files containing eval.
- B. Use Glob with a pattern like /<i>eval</i> to find files, then Read each matching file.
- C. Read the project's main entry file and follow import statements to trace where eval might be used.
- **D. Use Grep to search for the pattern "eval(" across all files in the codebase.** ✅

**Đáp án đúng: D**

_Mẹo: Cần tìm nội dung/chuỗi trong file code → chọn Grep (tìm theo nội dung); Glob dùng để tìm theo tên hoặc đường dẫn file. Phân biệt tìm nội dung với tìm tên file._

## Câu 144 (ID t1q144) - _Chọn 1_

Your test generation produces unit tests for new code, but reviews show 55% are low-value: trivial assertions that only verify functions don't throw exceptions, tests duplicating existing coverage, or tests ignoring your team's fixture conventions. How do you reduce the rate of low-value tests being generated in the first place?

> Quy trình sinh test của bạn tạo ra các unit test cho mã mới, nhưng các lần review cho thấy 55% là test giá trị thấp: các assertion tầm thường chỉ kiểm tra hàm không ném ngoại lệ, các test trùng lặp độ bao phủ hiện có, hoặc các test bỏ qua quy ước fixture của nhóm bạn. Làm thế nào để giảm tỷ lệ các test giá trị thấp được sinh ra ngay từ đầu?

- **A. Document testing standards in CLAUDE.md including valuable test criteria, available fixtures with intended use cases, and examples distinguishing meaningful behavioral tests from trivial assertions.** ✅
- B. Add post-generation coverage analysis that automatically filters out any generated test that doesn't increase line coverage beyond what existing tests provide.
- C. Implement a two-phase generation where a second Claude call scores each test against quality criteria, filtering out low-scoring tests before presenting results to developers.
- D. Restrict test generation to directories where historical quality metrics show higher acceptance rates, disabling it for areas where generated tests consistently require heavy editing.

**Đáp án đúng: A**

_Mẹo: Hỏi cách ngăn đầu ra kém chất lượng ngay từ đầu (không phải lọc sau) → chọn chuẩn hóa hướng dẫn trong CLAUDE.md kèm tiêu chí, fixture và ví dụ tốt/xấu._

## Câu 145 (ID t1q145) - _Chọn 1_

Your expense reimbursement agent processes employee requests using a process reimbursement tool. Company policy requires that reimbursements above $500 must be approved before funds are disbursed. The agent handles hundreds of requests daily, and you need the threshold enforcement to be tamper-proof regardless of how the agent is prompted ensures the $500 approval threshold cannot be bypassed?

> Agent hoàn trả chi phí của bạn xử lý các yêu cầu của nhân viên bằng một công cụ process reimbursement. Chính sách công ty yêu cầu các khoản hoàn trả trên $500 phải được phê duyệt trước khi giải ngân.  Agent xử lý hàng trăm yêu cầu mỗi ngày, và bạn cần việc thực thi ngưỡng này không thể bị can thiệp bất kể agent được prompt như thế nào, đảm bảo ngưỡng phê duyệt $500 không thể bị vượt qua?

- A. The process reimbursement tool accepts an approved by manager parameter. The system prompt instructs the agent to only set this to true after confirming that a manager approved the request. A nightly audit script reviews all reimbursements where approved by manager was set to true.
- B. Implement the threshold check in a PreToolUse hook that inspects the amount parameter before process reimbursement executes. If the amount exceeds $500, the hook modifies the context to add a requires approval: true flag, which the tool checks before disbursing.
- **C. The process reimbursement tool accepts amount and details, and internally enforces the threshold; amounts <$500 are auto-disbursed and the tool returns a success confirmation. Amounts >$500 cause the tool to create a pending approval request and return a status indicating manager review is pending.** ✅
- D. Provide two tools: auto reimburse (hard-coded limit of $500) and manager approval. Include detailed system prompt instructions telling the agent to check the amount and use the appropriate tool. Add a Post ToolUse hook that logs which tool was called for auditing.

**Đáp án đúng: C**

_Mẹo: Thấy yêu cầu chính sách không thể bị bypass dù prompt thế nào → chọn kiểm soát deterministic nằm trong code của tool (thực thi ngưỡng bên trong), loại phương án chỉ dặn trong prompt._

## Câu 146 (ID t1q146) - _Chọn 1_

Your portfolio value tool returns the total value of a user's investment portfolio. You're deciding between returning a structured JSON object with explicit fields versus returning information as a formatted text string. What is the primary advantage of using structured output with defined fields?

> Công cụ giá trị danh mục đầu tư của bạn trả về tổng giá trị danh mục đầu tư của người dùng. Bạn đang cân nhắc giữa việc trả về một đối tượng JSON có cấu trúc với các trường rõ ràng và việc trả về thông tin dưới dạng chuỗi văn bản đã định dạng. Ưu điểm chính của việc dùng đầu ra có cấu trúc với các trường được định nghĩa là gì?

- A. JSON schemas automatically validate that the underlying API returned correct data before the agent processes it.
- B. Structured JSON is processed deterministically by the model, significantly improving accuracy when extracting values.
- **C. The agent can reliably extract specific values without parsing free form text, reducing errors in subsequent operations.** ✅
- D. Structured JSON consumes significantly fewer tokens than natural language, substantially reducing API costs.

**Đáp án đúng: C**

_Mẹo: Hỏi lợi ích của tool trả về structured output → đáp án là agent trích giá trị đáng tin cậy, không phải parse text tự do, giảm lỗi ở bước sau. Loại các lợi ích không liên quan._

## Câu 147 (ID t1q147) - _Chọn 1_

Performance analysis reveals your context is composed of accumulated RAG results from all previous queries, which is crowding out conversation history and causing coherence degradation after 15+ turns. Which approach best addresses this issue?

> Phân tích hiệu năng cho thấy ngữ cảnh của bạn gồm các kết quả RAG tích lũy từ tất cả các truy vấn trước đó, chiếm hết chỗ của lịch sử hội thoại và gây suy giảm tính mạch lạc sau hơn 15 lượt. Cách tiếp cận nào giải quyết vấn đề này tốt nhất?

- A. Compress all RAG results into a consolidated summary document that updates incrementally after each retrieval
- **B. Implement a sliding window for RAG results from the last 2-3 queries while preserving conversation history** ✅
- C. Implement semantic deduplication to identify and remove redundant information across the accumulated RAG results and conversation turns
- D. Shift context budget to favor RAG results while reducing conversation history allocation

**Đáp án đúng: B**

_Mẹo: Thấy context bị kết quả RAG tích lũy lấn át hội thoại → chỉ giữ kết quả RAG của vài truy vấn gần nhất (sliding window), bảo toàn lịch sử hội thoại._

## Câu 148 (ID t1q148) - _Chọn 1_

Your team frequently migrates React components to Vue. You've written a step-by-step workflow for Claude Code to follow during each migration, and you want every developer on the team to invoke it by typing /migrate-component. The workflow should stay in sync as the team iterates on it. Where should you place the skill file?

> Nhóm của bạn thường xuyên chuyển các component React sang Vue. Bạn đã viết một quy trình từng bước để Claude Code làm theo trong mỗi lần chuyển đổi, và bạn muốn mọi lập trình viên trong nhóm gọi nó bằng cách gõ /migrate-component. Quy trình này cần luôn đồng bộ khi nhóm tiếp tục cải tiến nó. Bạn nên đặt file skill ở đâu?

- A. In the project's .claude/settings.json using a skillOverrides entry to register and define the workflow
- **B. In .claude/skills/migrate-component/SKILL.md at the project root, committed to version control** ✅
- C. In ~/.claude/skills/migrate-component/SKILL.md on each developer's machine
- D. As a detailed instruction block in the project's root CLAUDE.md file

**Đáp án đúng: B**

_Mẹo: Muốn cả team dùng chung một slash command/skill và luôn đồng bộ → đặt trong .claude/skills/ của project và commit vào version control, không đặt ở thư mục cá nhân._

## Câu 149 (ID t1q149) - _Chọn 1_

The system processes product reviews using tool use with a defined schema: rating (integer 1-5), pros (string array), cons (string array), and overall_sentiment (enum: positive, negative, mixed). Testing reveals two issues with brief or ambiguous reviews (~20% of the dataset): (1) for reviews like "Great product!", Claude fabricates specific pros and cons rather than indicating this information isn't explicitly stated, and (2) for sarcastic reviews like "Well that was... interesting", Claude picks sentiment arbitrarily since there's no option for ambiguous cases. What schema modification best addresses both issues?

> Hệ thống xử lý các đánh giá sản phẩm bằng tool use với một schema được định nghĩa: rating (số nguyên 1-5), pros (mảng chuỗi), cons (mảng chuỗi) và overall_sentiment (enum: positive, negative, mixed). Kiểm thử phát hiện hai vấn đề với các đánh giá ngắn hoặc mơ hồ (~20% tập dữ liệu): (1) với các đánh giá như "Great product!", Claude bịa ra các ưu điểm và nhược điểm cụ thể thay vì cho biết thông tin này không được nêu rõ, và (2) với các đánh giá mỉa mai như "Well that was... interesting", Claude chọn cảm xúc một cách tùy ý vì không có lựa chọn nào cho các trường hợp mơ hồ. Sửa đổi schema nào giải quyết tốt nhất cả hai vấn đề?

- A. Allow null values for pros/cons, and add "unclear" to the sentiment enum.
- B. Make pros and cons optional fields, and add "neutral" and "unclear" to the sentiment enum.
- C. Add an extraction_confidence field (0.0-1.0) for each value, and filter outputs where any confidence falls below a threshold.
- **D. Allow empty arrays for pros/cons as valid output, and add "unclear" to the sentiment enum.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy model bịa dữ liệu hoặc chọn bừa khi thông tin thiếu/mơ hồ → sửa schema: cho phép mảng rỗng hoặc null và thêm giá trị enum như unclear để có lối thoát hợp lệ._

## Câu 150 (ID t1q150) - _Chọn 1_

Production logs show that when the agent handles complex billing disputes requiring 6+ tool calls, it sometimes exhausts its max_turns limit after gathering data and before completing resolution or escalating. The team's goal is to guarantee that every customer interaction ends with either a completed resolution or a human escalation, regardless of how the agent loop terminates. Which approach achieves this guarantee?

> Log production cho thấy khi agent xử lý các tranh chấp thanh toán phức tạp cần 6+ lần gọi công cụ, đôi khi nó dùng hết giới hạn max_turns sau khi thu thập dữ liệu và trước khi hoàn tất giải quyết hoặc chuyển tiếp lên cấp trên. Mục tiêu của nhóm là đảm bảo mọi tương tác với khách hàng đều kết thúc bằng một giải quyết hoàn tất hoặc một chuyển tiếp cho con người, bất kể vòng lặp agent kết thúc theo cách nào. Cách tiếp cận nào đạt được sự đảm bảo này?

- **A. Add orchestration-layer code that checks the agent's outcome after each loop termination - if the loop ended without a completed resolution or escalation, programmatically call escalate_to_human with the accumulated conversation context and tool results.** ✅
- B. Add system prompt instructions telling the agent to call escalate_to_human with a summary of its findings whenever it determines it cannot resolve the dispute.
- C. Split the workflow into two sequential agent invocations — a first agent gathers information via get_customer and lookup_order, then the second agent uses that data and handles process_refund or escalate_to_human, each with separate turn budgets.
- D. Implement a pre-tool-use hook that counts tool invocations and terminates the loop with an automatic escalation once the agent reaches 80% of its remaining actions.

**Đáp án đúng: A**

_Mẹo: Thấy yêu cầu đảm bảo mọi tương tác đều kết thúc bằng resolution hoặc escalation bất kể loop dừng thế nào → chọn code ở orchestration layer kiểm tra và tự gọi escalation, không chỉ tăng max_turns hay sửa prompt._

## Câu 151 (ID t1q151) - _Chọn 1_

A developer uses Claude Code to refactor a function during their development session. Before committing, they ask the same Claude session to review the code for issues. Later, a separate automated CI review catches several bugs that the same-session review missed. What best explains this discrepancy?

> Một lập trình viên dùng Claude Code để refactor một hàm trong phiên phát triển của họ. Trước khi commit, họ yêu cầu chính phiên Claude đó review mã để tìm vấn đề. Sau đó, một bước review CI tự động riêng biệt phát hiện nhiều lỗi mà lần review trong cùng phiên đã bỏ sót. Điều gì giải thích tốt nhất sự chênh lệch này?

- A. The CI environment has access to the full codebase context while the local session only sees the current file
- **B. Claude retains context about its prior reasoning in the session, making it less likely to question its own decisions** ✅
- C. The extended session length caused the context window to fill with conversation history, leaving less room for thorough analysis
- D. The CI review uses a more specific prompt tailored for catching bugs, while the developer's request was too general

**Đáp án đúng: B**

_Mẹo: Thấy review trong cùng session bỏ sót lỗi mà reviewer độc lập bắt được → nguyên nhân là session giữ context lập luận trước đó nên thiên về bảo vệ quyết định cũ; dùng instance review riêng._

## Câu 152 (ID t1q152) - _Chọn 1_

You've configured your Claude agent with three MCP servers: one for git operations, one for Jira ticket management, and one for documentation search. When a user asks the agent to "create a branch for JIRA- 123 and add documentation links to the ticket," how does the agent access tools across these servers?

> Bạn đã cấu hình agent Claude với ba MCP server: một cho các thao tác git, một cho quản lý ticket Jira, và một cho tìm kiếm tài liệu. Khi người dùng yêu cầu agent "tạo một nhánh cho JIRA- 123 và thêm các liên kết tài liệu vào ticket", agent truy cập các công cụ trên các server này như thế nào?

- A. The agent automatically selects the most relevant server based on the request and loads only that server's tools.
- B. You must specify which MCP server to use for each turn, and the agent can only access one server's tools at a time.
- **C. Tools from all configured MCP servers are discovered at connection time and available simultaneously to the agent.** ✅
- D. The agent queries each server sequentially to determine which handles each tool, routing calls based on tool name prefixes.

**Đáp án đúng: C**

_Mẹo: Thấy nhiều MCP server cùng cấu hình → tool của tất cả server được khám phá lúc kết nối và dùng được đồng thời; không cần chuyển server hay chạy tuần tự._

## Câu 153 (ID t1q153) - _Chọn 1_

An engineer submits two requests: • Request A: "Rename the getUserData function to fetchUserProfile everywhere it's used." • Request B: "Improve error handling throughout the data processing module—add try/catch blocks, meaningful error messages, and ensure failures don't silently corrupt data." For which request does specifying an explicit multi-phase workflow (such as analyze propose implement with review) most improve outcome quality?

> Một kỹ sư gửi hai yêu cầu: • Yêu cầu A: "Đổi tên hàm getUserData thành fetchUserProfile ở mọi nơi nó được sử dụng." • Yêu cầu B: "Cải thiện việc xử lý lỗi trong toàn bộ module xử lý dữ liệu—thêm các khối try/catch, thông báo lỗi có ý nghĩa, và đảm bảo các lỗi không âm thầm làm hỏng dữ liệu." Việc chỉ định một quy trình nhiều giai đoạn rõ ràng (chẳng hạn phân tích, đề xuất, triển khai kèm review) cải thiện chất lượng kết quả nhiều nhất cho yêu cầu nào?

- A. Neither request benefits significantly
- B. Request A, the function rename task
- C. Both requests benefit equally
- **D. Request B, the error handling task** ✅

**Đáp án đúng: D**

_Mẹo: Hỏi khi nào cần quy trình nhiều pha (analyze, propose, implement, review) → chọn tác vụ mở, cần phán đoán; tác vụ cơ học rõ ràng như đổi tên hàm thì không cần._

## Câu 154 (ID t1q154) - _Chọn 1_

During initial testing of the automated review pipeline, you notice that reviews on large PRs (50+ changed files) sometimes take over 20 minutes and cost $8-12 per run due to extensive agentic loops — Claude reads files, runs analysis tools, and iterates many times. Your team needs each invocation to abort once it reaches a fixed iteration count and a fixed dollar amount, enforced by Claude Code itself rather than the surrounding job runner. Which configuration change directly enforces both of those per-invocation caps?

> Trong quá trình kiểm thử ban đầu của pipeline review tự động, bạn nhận thấy các review trên PR lớn (50+ file thay đổi) đôi khi mất hơn 20 phút và tốn $8-12 mỗi lần chạy do các vòng lặp agentic mở rộng — Claude đọc file, chạy các công cụ phân tích và lặp lại nhiều lần. Nhóm của bạn cần mỗi lần gọi tự hủy khi đạt đến số lần lặp cố định và số tiền cố định, do chính Claude Code thực thi chứ không phải job runner bên ngoài. Thay đổi cấu hình nào trực tiếp thực thi cả hai giới hạn trên mỗi lần gọi này?

- **A. Add --max-turns 10 --max-budget-usd 2.00 to the claude -p invocation to cap iterations and spend.** ✅
- B. Set --permission-mode dontAsk to auto-deny any tool permission requests not in the explicitly allowed set.
- C. Switch the --model flag to a smaller, cheaper model so each iteration uses fewer tokens and lower per- call cost.
- D. Set timeout-minutes: 5 on the GitHub Actions job step and monitor per-run costs via the Anthropic Console usage dashboard.

**Đáp án đúng: A**

_Mẹo: Cần giới hạn số vòng và chi phí mỗi lần chạy do chính Claude Code thực thi → dùng cờ CLI --max-turns và --max-budget-usd với claude -p, không dựa vào timeout của job runner._

## Câu 155 (ID t1q155) - _Chọn 1_

Your update_user_profile tool accepts a user_id (required) and an optional fields_to_update object. In testing, Claude frequently omits user_id or passes incorrectly structured data. What is most critical for helping Claude understand what parameter values to provide?

> Công cụ update_user_profile của bạn nhận user_id (bắt buộc) và một đối tượng fields_to_update tùy chọn. Trong quá trình kiểm thử, Claude thường bỏ sót user_id hoặc truyền dữ liệu có cấu trúc không đúng. Điều gì quan trọng nhất để giúp Claude hiểu cần cung cấp giá trị tham số nào?

- A. Verbose parameter names encoding format hints, such as user_id_string_uuid_format
- **B. Clear parameter descriptions explaining expected format, such as "user_id : UUID of the user to update (required)"** ✅
- C. Detailed error responses explaining why invalid parameter values were rejected
- D. Strict JSON Schema type constraints marking user_id as required and defining fields_to_update as an object type

**Đáp án đúng: B**

_Mẹo: Thấy Claude thiếu hoặc sai định dạng tham số của tool → điều quyết định là mô tả tham số rõ ràng (định dạng, ví dụ, bắt buộc hay không), không phải đổi tên tool hay thêm prompt._

## Câu 156 (ID t1q156) - _Chọn 1_

Your conversation history includes two types of content: persistent story elements (character backgrounds, plot structure, world rules) that must remain consistent throughout, and extensive brainstorming discussion that's mostly ephemeral. After 40+ turns, you're hitting context limits and users report the assistant "forgets" established character traits, breaking narrative consistency. Which approach best ensures persistent story elements remain available to the model while reclaiming context space?

> Lịch sử hội thoại của bạn gồm hai loại nội dung: các yếu tố câu chuyện bền vững (tiểu sử nhân vật, cấu trúc cốt truyện, quy tắc thế giới) phải nhất quán xuyên suốt, và phần thảo luận brainstorm dài dòng chủ yếu chỉ mang tính tạm thời. Sau hơn 40 lượt, bạn chạm giới hạn ngữ cảnh và người dùng báo rằng trợ lý "quên" các đặc điểm nhân vật đã được thiết lập, làm hỏng tính nhất quán của mạch truyện. Cách tiếp cận nào đảm bảo tốt nhất các yếu tố câu chuyện bền vững luôn sẵn có cho mô hình đồng thời giải phóng không gian ngữ cảnh?

- **A. Separate persistent story elements into a retained "story bible" section at context start, applying trimming or summarization only to brainstorming discussion.** ✅
- B. Apply a sliding-window approach keeping only the most recent 25 turns, relying on the model to infer earlier context from recent discussion flow.
- C. Summarize the entire conversation history into a condensed synopsis every 20 turns, replacing the full history to free up tokens.
- D. Store all history in a vector database and retrieve semantically similar passages for each new message, replacing conversation history with retrieved chunks.

**Đáp án đúng: A**

_Mẹo: Thấy hội thoại dài vừa có thông tin cốt lõi cần nhất quán vừa có phần tạm thời → tách phần bền vững thành khối giữ lại cố định, chỉ cắt hoặc tóm tắt phần thảo luận tạm._

## Câu 157 (ID t1q157) - _Chọn 1_

Users frequently refine their search criteria mid-conversation. You notice a pattern: when users say things like "Actually, let's raise the budget to $650K" or "I'd prefer a condo now instead of a house," the assistant sometimes continues referencing the original preferences in later responses—even though the updates are clearly present in the conversation history. Context usage is only at 35% capacity. Which solution most reliably ensures the model uses the current preferences?

> Người dùng thường tinh chỉnh tiêu chí tìm kiếm giữa chừng cuộc hội thoại. Bạn nhận thấy một quy luật: khi người dùng nói những câu như "Actually, let's raise the budget to $650K" hoặc "I'd prefer a condo now instead of a house", trợ lý đôi khi vẫn tiếp tục dựa vào các tùy chọn ban đầu trong các phản hồi sau đó—dù các cập nhật hiển nhiên có trong lịch sử hội thoại. Mức sử dụng ngữ cảnh chỉ ở 35% dung lượng. Giải pháp nào đảm bảo đáng tin cậy nhất việc mô hình dùng các tùy chọn hiện tại?

- A. Implement conversation pruning to remove turns containing outdated preferences, ensuring only current ones remain in context.
- B. Add system prompt instructions emphasizing that the model should always prioritize the most recently stated preferences over earlier ones.
- C. Include few-shot examples showing the assistant correctly acknowledging and applying preference changes in responses.
- **D. Maintain a structured state object with current preferences, update it on changes, and include it in each request.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy model dùng sở thích cũ dù cập nhật đã có trong lịch sử và context còn rộng → duy trì structured state object chứa trạng thái hiện tại, cập nhật và gửi kèm mỗi request._

## Câu 158 (ID t1q158) - _Chọn 1_

After deploying automated code review, developers report that approximately 35% of flagged findings are false positives falling into consistent patterns: style suggestion contradicting team conventions, security warnings for patterns safe in your deployment context, and performance suggestions that would degrade your specific use case. You want to reduce false positives while maintaining the ability to catch genuine issues. Which approach best enables the model to generalize its judgment to novel code patterns it hasn't seen before?

> Sau khi triển khai review mã tự động, các lập trình viên báo rằng khoảng 35% phát hiện được gắn cờ là dương tính giả theo các mẫu nhất quán: gợi ý về phong cách mâu thuẫn với quy ước của nhóm, cảnh báo bảo mật cho các mẫu an toàn trong bối cảnh triển khai của bạn, và gợi ý hiệu năng sẽ làm giảm hiệu suất cho trường hợp sử dụng cụ thể của bạn. Bạn muốn giảm dương tính giả mà vẫn duy trì khả năng phát hiện các vấn đề thực sự. Cách tiếp cận nào giúp mô hình khái quát hóa phán đoán của nó cho các mẫu mã mới chưa từng thấy tốt nhất?

- A. Create a comprehensive written specification of all patterns that should not be flagged, then include this full documentation in the system prompt.
- B. Implement post-processing that uses keyword matching to filter out findings containing terms like "convention," "context-dependent," or "trade-off."
- C. Add instructions to your system prompt to "be conservative," "only flag definite issues," and "consider that some patterns may be intentional."
- **D. Include few-shot examples in your prompt showing annotated code snippets that distinguish acceptable patterns from genuine issues in each category.** ✅

**Đáp án đúng: D**

_Mẹo: Thấy cần model khái quát hóa phán đoán cho mẫu mới và giảm false positive theo nhóm → dùng few-shot examples có chú thích phân biệt mẫu chấp nhận được với lỗi thật, không chỉ liệt kê rule._

## Câu 159 (ID t1q159) - _Chọn 1_

You are setting up a non-interactive automated code review pipeline using Claude Code. You want Claude to analyze a pulled Git diff (git diff) against the main branch and apply a custom set of code review instructions. However, you notice that when you run the pipeline, Claude only looks at the raw diff text itself and completely stops using its file-reading or code navigation tools. As a result, it fails to inspect the broader codebase repository context, which is critical because the diff modifies a core function called by many other external modules. Which change to the CLI invocation will cause Claude to read related files in the repository while still successfully applying your custom review instructions?

> Bạn đang thiết lập một pipeline review mã tự động không tương tác bằng Claude Code. Bạn muốn Claude phân tích một Git diff đã kéo về (git diff) so với nhánh main và áp dụng một bộ hướng dẫn review mã tùy chỉnh. Tuy nhiên, bạn nhận thấy khi chạy pipeline, Claude chỉ nhìn vào chính văn bản diff thô và hoàn toàn ngừng dùng các công cụ đọc file hoặc điều hướng mã. Kết quả là nó không kiểm tra được ngữ cảnh rộng hơn của kho mã, điều này rất quan trọng vì diff sửa đổi một hàm cốt lõi được nhiều module bên ngoài khác gọi. Thay đổi nào đối với lệnh gọi CLI sẽ khiến Claude đọc các file liên quan trong kho mã mà vẫn áp dụng thành công các hướng dẫn review tùy chỉnh của bạn?

- **A. Replace --system-prompt with --append-system-prompt so your review instructions are added to Claude Code's default prompt instead of overwriting the built-in guidance for using file-reading and code navigation tools.** ✅
- B. Remove --system-prompt entirely and place the review instructions in a CLAUDE.md file at the repo root, since --system-prompt is incompatible with tool use under -p.
- C. Stop piping the diff via stdin and instead embed the diff contents inside the prompt string, so Claude Code treats the invocation as an agentic session rather than a stream-processing one.
- D. Keep --system-prompt and add --allowedTools "Read, Glob, Grep" so that the non-interactive mode permits file system tools that it otherwise disables.

**Đáp án đúng: A**

_Mẹo: Thấy Claude Code ngừng dùng tool đọc file khi chạy headless với --system-prompt → dùng --append-system-prompt để thêm hướng dẫn mà vẫn giữ prompt mặc định về tool._

## Câu 160 (ID t1q160) - _Chọn 1_

Your development team is using Claude Code to automate test generation across a large codebase. However, developers are frequently rejecting the generated test suites because Claude creates a high volume of trivial assertions or tests that merely maximize line coverage without validating meaningful behavioral logic or edge cases. You want to guide Claude to generate high-quality, production-ready tests directly without introducing high latency or modifying the core pipeline script. Which strategy best ensures that high-quality, meaningful tests are generated in the first place?

> Nhóm phát triển của bạn đang dùng Claude Code để tự động hóa việc sinh test trên một codebase lớn. Tuy nhiên, các lập trình viên thường xuyên từ chối các bộ test được sinh ra vì Claude tạo ra số lượng lớn các assertion tầm thường hoặc các test chỉ nhằm tối đa hóa độ bao phủ dòng mã mà không kiểm chứng logic hành vi có ý nghĩa hay các trường hợp biên. Bạn muốn hướng dẫn Claude sinh trực tiếp các test chất lượng cao, sẵn sàng cho production mà không làm tăng độ trễ hay sửa đổi script pipeline cốt lõi. Chiến lược nào đảm bảo tốt nhất các test chất lượng cao, có ý nghĩa được sinh ra ngay từ đầu?

- **A. Document testing standards in CLAUDE.md including valuable test criteria, available fixtures with intended use cases, and examples distinguishing meaningful behavioral tests from trivial assertions.** ✅
- B. Implement a two-phase generation where a second Claude call scores each test against quality criteria, filtering out low-scoring tests before presenting results to developers.
- C. Add post-generation coverage analysis that automatically filters out any generated test that doesn't increase line coverage beyond what existing tests provide.
- D. Restrict test generation to directories where historical quality metrics show higher acceptance rates, disabling it for areas where generated tests consistently require heavy editing.

**Đáp án đúng: A**

_Mẹo: Muốn test sinh ra chất lượng cao ngay từ đầu mà không thêm độ trễ hay sửa pipeline → ghi tiêu chuẩn test, fixture và ví dụ tốt/xấu vào CLAUDE.md, thay vì thêm bước lọc sau._

## Câu 161 (ID t1q161) - _Chọn 1_

Your music discovery assistant should consistently maintain an enthusiastic tone, explain its reasoning for each recommendation, and ask clarifying questions to better understand user preferences. You want this behavior to persist reliably across all user interactions. Where should you define these behavioral guidelines?

> Trợ lý khám phá âm nhạc của bạn cần luôn duy trì giọng điệu nhiệt tình, giải thích lý do cho từng đề xuất và đặt các câu hỏi làm rõ để hiểu rõ hơn sở thích của người dùng. Bạn muốn hành vi này được duy trì đáng tin cậy trong mọi tương tác của người dùng. Bạn nên định nghĩa các hướng dẫn hành vi này ở đâu?

- A. In the first assistant message, instructing Claude to follow these guidelines going forward
- B. In environmental variables that your application passes to the API client
- C. Prepended to each user message before sending to the API
- **D. In the system prompt** ✅

**Đáp án đúng: D**

_Mẹo: Thấy hành vi, giọng điệu cần nhất quán qua mọi tương tác → đặt trong system prompt (áp dụng mọi lượt), không đặt trong tin nhắn user lẻ._

## Câu 162 (ID t1q162) - _Chọn 1_

Your team is configuring MCP servers in Claude Code. You want to add a shared venue lookup server that all team members should have access to, and you personally want to add an experimental music playlist server that only you are testing. Which configuration approach correctly applies MCP server scopes?

> Nhóm của bạn đang cấu hình các MCP server trong Claude Code. Bạn muốn thêm một server tra cứu địa điểm dùng chung mà mọi thành viên trong nhóm đều có thể truy cập, và cá nhân bạn muốn thêm một server playlist nhạc thử nghiệm mà chỉ mình bạn đang kiểm thử. Cách cấu hình nào áp dụng đúng các phạm vi (scope) của MCP server?

- A. Add venue server to ~/.claude.json and playlist server to .mcp.json
- **B. Add venue server to .mcp.json and playlist server to ~/.claude.json** ✅
- C. Add both servers to the project-level .mcp.json file
- D. Add both servers to your local ~/.claude.json

**Đáp án đúng: B**

_Mẹo: Phân biệt scope MCP: server dùng chung cả team → .mcp.json (project, commit vào repo); server thử nghiệm riêng cá nhân → ~/.claude.json (user/local scope)._

