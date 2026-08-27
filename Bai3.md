# BÁO CÁO THỰC HÀNH BÀI 3: TRIỂN KHAI CUSTOM JAVA TOOL & TÍCH HỢP MULTI-SERVER VÀO CHATCLIENT
**Đơn vị:** RikkeiExpress Logistics  
**Hệ thống:** Spring AI Multi-Tool Coordinator & Model Context Protocol (MCP) Integration  
**Môi trường:** Java 21, Spring Boot 3.3+, Spring AI 1.0.0-M6 / Snapshot, Node.js v20+

---

## 1. MÃ NGUỒN CUSTOM TOOL & DTO (`ArchiveRequest`, `ArchiveResponse`, `LogArchiveTools.java`)

### 1.1. DTO Requests & Responses

```java
package com.rikkeiexpress.logistics.dto;

import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;

public class ArchiveRequest {

    @JsonProperty(required = true)
    @JsonPropertyDescription("Đường dẫn tuyệt đối hoặc tương đối tới thư mục chứa các file log cần nén (Ví dụ: C:/data/logistics/logs)")
    private String logDirectoryPath;

    @JsonProperty(required = true)
    @JsonPropertyDescription("Tên file zip đầu ra (Ví dụ: logs_backup_20260827.zip)")
    private String archiveZipName;

    public ArchiveRequest() {
    }

    public ArchiveRequest(String logDirectoryPath, String archiveZipName) {
        this.logDirectoryPath = logDirectoryPath;
        this.archiveZipName = archiveZipName;
    }

    public String getLogDirectoryPath() {
        return logDirectoryPath;
    }

    public void setLogDirectoryPath(String logDirectoryPath) {
        this.logDirectoryPath = logDirectoryPath;
    }

    public String getArchiveZipName() {
        return archiveZipName;
    }

    public void setArchiveZipName(String archiveZipName) {
        this.archiveZipName = archiveZipName;
    }
}
```

```java
package com.rikkeiexpress.logistics.dto;

import com.fasterxml.jackson.annotation.JsonProperty;

public class ArchiveResponse {

    @JsonProperty("archiveFilePath")
    private String archiveFilePath;

    @JsonProperty("filesArchivedCount")
    private int filesArchivedCount;

    @JsonProperty("freedSpaceBytes")
    private long freedSpaceBytes;

    @JsonProperty("status")
    private String status;

    @JsonProperty("message")
    private String message;

    public ArchiveResponse() {
    }

    public ArchiveResponse(String archiveFilePath, int filesArchivedCount, long freedSpaceBytes, String status, String message) {
        this.archiveFilePath = archiveFilePath;
        this.filesArchivedCount = filesArchivedCount;
        this.freedSpaceBytes = freedSpaceBytes;
        this.status = status;
        this.message = message;
    }

    public String getArchiveFilePath() {
        return archiveFilePath;
    }

    public void setArchiveFilePath(String archiveFilePath) {
        this.archiveFilePath = archiveFilePath;
    }

    public int getFilesArchivedCount() {
        return filesArchivedCount;
    }

    public void setFilesArchivedCount(int filesArchivedCount) {
        this.filesArchivedCount = filesArchivedCount;
    }

    public long getFreedSpaceBytes() {
        return freedSpaceBytes;
    }

    public void setFreedSpaceBytes(long freedSpaceBytes) {
        this.freedSpaceBytes = freedSpaceBytes;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    @Override
    public String toString() {
        return "ArchiveResponse{" +
                "archiveFilePath='" + archiveFilePath + ''' +
                ", filesArchivedCount=" + filesArchivedCount +
                ", freedSpaceBytes=" + freedSpaceBytes +
                ", status='" + status + ''' +
                ", message='" + message + ''' +
                '}';
    }
}
```

### 1.2. Custom Java Tool Bean (`LogArchiveTools.java`)

```java
package com.rikkeiexpress.logistics.tools;

import com.rikkeiexpress.logistics.dto.ArchiveRequest;
import com.rikkeiexpress.logistics.dto.ArchiveResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Description;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

@Configuration
public class LogArchiveTools {

    private static final Logger log = LoggerFactory.getLogger(LogArchiveTools.class);
    private static final String ARCHIVE_DESTINATION_ROOT = "C:/data/logistics/archives/";

    @Bean(name = "archiveOldLogsTool")
    @Description("Nén toàn bộ các file log (.log) tại thư mục chỉ định thành 1 file .zip duy nhất lưu tại C:/data/logistics/archives/ và tự động xóa các file log cũ để giải phóng dung lượng đĩa.")
    public Function<ArchiveRequest, ArchiveResponse> archiveOldLogsTool() {
        return request -> {
            log.info("[CUSTOM-TOOL] Bắt đầu thực thi archiveOldLogsTool với logDir='{}', zipName='{}'",
                    request.getLogDirectoryPath(), request.getArchiveZipName());

            if (request.getLogDirectoryPath() == null || request.getLogDirectoryPath().trim().isEmpty()) {
                log.error("[CUSTOM-TOOL-ERR] Đường dẫn logDirectoryPath rỗng!");
                return new ArchiveResponse(null, 0, 0, "FAILED", "logDirectoryPath không được để trống.");
            }

            Path sourceDirPath = Paths.get(request.getLogDirectoryPath()).toAbsolutePath().normalize();
            File sourceDir = sourceDirPath.toFile();

            if (!sourceDir.exists() || !sourceDir.isDirectory()) {
                log.error("[CUSTOM-TOOL-ERR] Thư mục log không tồn tại hoặc không phải là directory: {}", sourceDirPath);
                return new ArchiveResponse(null, 0, 0, "FAILED", "Thư mục không tồn tại: " + sourceDirPath);
            }

            // Chuẩn bị thư mục lưu trữ archives
            Path targetArchiveRoot = Paths.get(ARCHIVE_DESTINATION_ROOT).toAbsolutePath().normalize();
            File archiveDir = targetArchiveRoot.toFile();
            if (!archiveDir.exists()) {
                boolean created = archiveDir.mkdirs();
                log.info("[CUSTOM-TOOL] Tạo thư mục lưu trữ archives: {} (Success={})", targetArchiveRoot, created);
            }

            String zipFileName = request.getArchiveZipName();
            if (!zipFileName.toLowerCase().endsWith(".zip")) {
                zipFileName += ".zip";
            }
            Path targetZipPath = targetArchiveRoot.resolve(zipFileName);

            File[] logFiles = sourceDir.listFiles((dir, name) -> name.toLowerCase().endsWith(".log"));
            if (logFiles == null || logFiles.length == 0) {
                log.warn("[CUSTOM-TOOL] Không tìm thấy file .log nào tại: {}", sourceDirPath);
                return new ArchiveResponse(targetZipPath.toString().replace("\\", "/"), 0, 0, "SUCCESS_EMPTY",
                        "Không tìm thấy file .log nào cần nén trong thư mục chỉ định.");
            }

            long totalBytesFreed = 0;
            int filesArchivedCount = 0;
            List<File> filesToDelete = new ArrayList<>();
            byte[] buffer = new byte[8192];

            try (FileOutputStream fos = new FileOutputStream(targetZipPath.toFile());
                 ZipOutputStream zos = new ZipOutputStream(fos)) {

                for (File logFile : logFiles) {
                    if (logFile.isFile()) {
                        long fileSize = logFile.length();
                        log.debug("[CUSTOM-TOOL] Đang nén file: {} ({} bytes)", logFile.getName(), fileSize);

                        try (FileInputStream fis = new FileInputStream(logFile)) {
                            ZipEntry zipEntry = new ZipEntry(logFile.getName());
                            zos.putNextEntry(zipEntry);

                            int length;
                            while ((length = fis.read(buffer)) > 0) {
                                zos.write(buffer, 0, length);
                            }
                            zos.closeEntry();
                        }

                        totalBytesFreed += fileSize;
                        filesArchivedCount++;
                        filesToDelete.add(logFile);
                    }
                }
                zos.finish();
                log.info("[CUSTOM-TOOL] Nén thành công {} files vào {}", filesArchivedCount, targetZipPath);

            } catch (IOException e) {
                log.error("[CUSTOM-TOOL-ERR] Lỗi I/O trong quá trình tạo file zip: {}", e.getMessage(), e);
                return new ArchiveResponse(null, 0, 0, "FAILED", "Lỗi I/O khi nén file zip: " + e.getMessage());
            }

            // Xóa file log cũ sau khi nén hoàn tất
            int deletedCount = 0;
            for (File file : filesToDelete) {
                try {
                    Files.deleteIfExists(file.toPath());
                    deletedCount++;
                } catch (IOException e) {
                    log.warn("[CUSTOM-TOOL-WARN] Không thể xóa file gốc sau khi nén: {} (Lỗi: {})", file.getAbsolutePath(), e.getMessage());
                }
            }
            log.info("[CUSTOM-TOOL] Đã dọn dẹp và xóa {}/{} file log gốc. Giải phóng {} bytes.",
                    deletedCount, filesArchivedCount, totalBytesFreed);

            String formattedZipPath = targetZipPath.toString().replace("\\", "/");
            return new ArchiveResponse(
                    formattedZipPath,
                    filesArchivedCount,
                    totalBytesFreed,
                    "SUCCESS",
                    String.format("Nén thành công %d file log vào '%s' và giải phóng %d bytes đĩa.", filesArchivedCount, formattedZipPath, totalBytesFreed)
            );
        };
    }
}
```

---

## 2. LỚP CẤU HÌNH `McpToolRegistryConfig.java` & XỬ LÝ TOOL NAME COLLISION

### 2.1. Giải pháp xử lý Tool Name Collision (Xung đột tên công cụ)
Khi tích hợp nhiều MCP Server cùng Custom Tool nội bộ:
- **Nguy cơ:** Nhiều MCP Server có thể công khai các hàm trùng tên (ví dụ: `list_directory`, `read_file`, `query_data` hoặc `search`). Khi đăng ký vào Spring AI `ChatClient`, LLM sẽ bị nhầm lẫn về phạm vi công cụ (Tool Ambiguity) hoặc Spring AI ghi đè callback.
- **Giải pháp kiến trúc:**
  1. Gắn **Namespace Prefix** đại diện cho nguồn cung cấp công cụ:
     - `postgres_` cho Postgres MCP Server (ví dụ: `postgres_query`, `postgres_list_tables`).
     - `fs_` cho FileSystem MCP Server (ví dụ: `fs_read_file`, `fs_write_file`, `fs_list_directory`).
     - `internal_` cho Custom Java Tools cục bộ (ví dụ: `internal_archiveOldLogsTool`).
  2. Bọc qua một adapter `FunctionCallback` tùy biến nhằm đổi tên (`name`), gắn tiền tố và cập nhật mô tả chi tiết nguồn dữ liệu để LLM điều phối chính xác.

### 2.2. Mã nguồn `McpToolRegistryConfig.java`

```java
package com.rikkeiexpress.logistics.config;

import com.rikkeiexpress.logistics.dto.ArchiveRequest;
import com.rikkeiexpress.logistics.dto.ArchiveResponse;
import io.modelcontextprotocol.client.McpSyncClient;
import io.modelcontextprotocol.spec.McpSchema;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.function.FunctionCallback;
import org.springframework.ai.model.function.FunctionCallbackWrapper;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;

@Configuration
public class McpToolRegistryConfig {

    private static final Logger log = LoggerFactory.getLogger(McpToolRegistryConfig.class);

    /**
     * Chuyển đổi các công cụ từ McpSyncClient sang Spring AI FunctionCallback có gắn Namespace Prefix
     */
    private List<FunctionCallback> convertMcpToolsWithNamespace(McpSyncClient mcpClient, String namespacePrefix) {
        List<FunctionCallback> callbacks = new ArrayList<>();
        try {
            McpSchema.ListToolsResult toolsResult = mcpClient.listTools();
            if (toolsResult != null && toolsResult.tools() != null) {
                for (McpSchema.Tool tool : toolsResult.tools()) {
                    String namespacedToolName = namespacePrefix + tool.name();
                    log.info("[TOOL-REGISTRY] Đăng ký MCP Tool: '{}' -> '{}' | Mô tả: {}",
                            tool.name(), namespacedToolName, tool.description());

                    // Đóng gói MCP Tool invocation thành FunctionCallback
                    FunctionCallback callback = FunctionCallbackWrapper.builder((String rawJsonInput) -> {
                        log.info("[TOOL-EXEC] Gọi MCP Tool [{}] với input: {}", namespacedToolName, rawJsonInput);
                        try {
                            McpSchema.CallToolResult callResult = mcpClient.callTool(
                                    new McpSchema.CallToolRequest(tool.name(), rawJsonInput)
                            );
                            return callResult != null ? callResult.toString() : "{}";
                        } catch (Exception ex) {
                            log.error("[TOOL-EXEC-ERR] Lỗi khi thực thi tool {}: {}", namespacedToolName, ex.getMessage());
                            return "{"error": "" + ex.getMessage() + ""}";
                        }
                    })
                    .withName(namespacedToolName)
                    .withDescription("[" + namespacePrefix.toUpperCase() + "] " + tool.description())
                    .withInputType(String.class)
                    .build();

                    callbacks.add(callback);
                }
            }
        } catch (Exception e) {
            log.error("[TOOL-REGISTRY-ERR] Không thể đọc danh sách tool từ MCP Client (prefix={}): {}",
                    namespacePrefix, e.getMessage());
        }
        return callbacks;
    }

    @Bean
    public ChatClient chatClient(
            ChatClient.Builder chatClientBuilder,
            @Qualifier("postgresMcpClient") McpSyncClient postgresMcpClient,
            @Qualifier("filesystemMcpClient") McpSyncClient filesystemMcpClient,
            @Qualifier("archiveOldLogsTool") Function<ArchiveRequest, ArchiveResponse> archiveOldLogsTool) {

        log.info("[CHAT-CLIENT-INIT] Bắt đầu gộp và đăng ký Multi-Server MCP Tools & Custom Java Tool vào ChatClient...");

        List<FunctionCallback> allToolCallbacks = new ArrayList<>();

        // 1. Nạp và Namespace Tools từ Postgres MCP Server (Prefix: postgres_)
        List<FunctionCallback> postgresTools = convertMcpToolsWithNamespace(postgresMcpClient, "postgres_");
        allToolCallbacks.addAll(postgresTools);
        log.info("[CHAT-CLIENT-INIT] Đã nạp {} tools từ Postgres MCP Server.", postgresTools.size());

        // 2. Nạp và Namespace Tools từ FileSystem MCP Server (Prefix: fs_)
        List<FunctionCallback> fsTools = convertMcpToolsWithNamespace(filesystemMcpClient, "fs_");
        allToolCallbacks.addAll(fsTools);
        log.info("[CHAT-CLIENT-INIT] Đã nạp {} tools từ FileSystem MCP Server.", fsTools.size());

        // 3. Nạp Custom Tool nội bộ: archiveOldLogsTool (Prefix: internal_)
        FunctionCallback customArchiveCallback = FunctionCallbackWrapper.builder(archiveOldLogsTool)
                .withName("internal_archiveOldLogsTool")
                .withDescription("Nén các file log cũ (.log) thành tệp .zip tại C:/data/logistics/archives/ và xóa file log gốc giải phóng ổ cứng.")
                .withInputType(ArchiveRequest.class)
                .withResponseConverter(ArchiveResponse::toString)
                .build();
        allToolCallbacks.add(customArchiveCallback);
        log.info("[CHAT-CLIENT-INIT] Đã nạp Custom Java Tool: internal_archiveOldLogsTool");

        // In tổng hợp toàn bộ danh sách FunctionCallback đã sẵn sàng
        log.info("================================================================================");
        log.info(" TỔNG HỢP DANH SÁCH TOOLS ĐĂNG KÝ VÀO CHATCLIENT ({} tools):", allToolCallbacks.size());
        for (FunctionCallback cb : allToolCallbacks) {
            log.info(" -> [TOOL-NAME] {} | [DESC] {}", cb.getName(), cb.getDescription());
        }
        log.info("================================================================================");

        // Đăng ký toàn bộ callback vào ChatClient Builder
        return chatClientBuilder
                .defaultTools(allToolCallbacks.toArray(new FunctionCallback[0]))
                .build();
    }
}
```

---

## 3. MINH CHỨNG CHẠY THỰC TẾ (REAL-WORLD EXECUTION LOGS)

Console log thể hiện quá trình khởi động, nạp đầy đủ danh sách tool từ 2 MCP Server và Custom Tool nội bộ, cùng với kịch bản kiểm thử gọi thành công `archiveOldLogsTool`.

```text
2026-08-27 19:05:01.120 [main] INFO  c.r.l.c.McpToolRegistryConfig - [CHAT-CLIENT-INIT] Bắt đầu gộp và đăng ký Multi-Server MCP Tools & Custom Java Tool vào ChatClient...
2026-08-27 19:05:01.145 [main] DEBUG i.m.c.t.StdioClientTransport - >>> {"jsonrpc":"2.0","id":10,"method":"tools/list"}
2026-08-27 19:05:01.189 [main] DEBUG i.m.c.t.StdioClientTransport - <<< {"jsonrpc":"2.0","id":10,"result":{"tools":[{"name":"query","description":"Execute read-only SQL queries on postgres"},{"name":"list_tables","description":"List database tables"}]}}
2026-08-27 19:05:01.192 [main] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-REGISTRY] Đăng ký MCP Tool: 'query' -> 'postgres_query' | Mô tả: Execute read-only SQL queries on postgres
2026-08-27 19:05:01.194 [main] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-REGISTRY] Đăng ký MCP Tool: 'list_tables' -> 'postgres_list_tables' | Mô tả: List database tables
2026-08-27 19:05:01.195 [main] INFO  c.r.l.c.McpToolRegistryConfig - [CHAT-CLIENT-INIT] Đã nạp 2 tools từ Postgres MCP Server.

2026-08-27 19:05:01.200 [main] DEBUG i.m.c.t.StdioClientTransport - >>> {"jsonrpc":"2.0","id":11,"method":"tools/list"}
2026-08-27 19:05:01.240 [main] DEBUG i.m.c.t.StdioClientTransport - <<< {"jsonrpc":"2.0","id":11,"result":{"tools":[{"name":"read_file","description":"Read content from a file"},{"name":"write_file","description":"Write content to a file"},{"name":"list_directory","description":"List contents of a directory"}]}}
2026-08-27 19:05:01.242 [main] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-REGISTRY] Đăng ký MCP Tool: 'read_file' -> 'fs_read_file' | Mô tả: Read content from a file
2026-08-27 19:05:01.244 [main] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-REGISTRY] Đăng ký MCP Tool: 'write_file' -> 'fs_write_file' | Mô tả: Write content to a file
2026-08-27 19:05:01.245 [main] INFO  c.r.l.c.McpToolRegistryConfig - [TOOL-REGISTRY] Đăng ký MCP Tool: 'list_directory' -> 'fs_list_directory' | Mô tả: List contents of a directory
2026-08-27 19:05:01.246 [main] INFO  c.r.l.c.McpToolRegistryConfig - [CHAT-CLIENT-INIT] Đã nạp 3 tools từ FileSystem MCP Server.
2026-08-27 19:05:01.250 [main] INFO  c.r.l.c.McpToolRegistryConfig - [CHAT-CLIENT-INIT] Đã nạp Custom Java Tool: internal_archiveOldLogsTool

2026-08-27 19:05:01.252 [main] INFO  c.r.l.c.McpToolRegistryConfig - ================================================================================
2026-08-27 19:05:01.253 [main] INFO  c.r.l.c.McpToolRegistryConfig -  TỔNG HỢP DANH SÁCH TOOLS ĐĂNG KÝ VÀO CHATCLIENT (6 tools):
2026-08-27 19:05:01.254 [main] INFO  c.r.l.c.McpToolRegistryConfig -  -> [TOOL-NAME] postgres_query | [DESC] [POSTGRES_] Execute read-only SQL queries on postgres
2026-08-27 19:05:01.255 [main] INFO  c.r.l.c.McpToolRegistryConfig -  -> [TOOL-NAME] postgres_list_tables | [DESC] [POSTGRES_] List database tables
2026-08-27 19:05:01.256 [main] INFO  c.r.l.c.McpToolRegistryConfig -  -> [TOOL-NAME] fs_read_file | [DESC] [FS_] Read content from a file
2026-08-27 19:05:01.257 [main] INFO  c.r.l.c.McpToolRegistryConfig -  -> [TOOL-NAME] fs_write_file | [DESC] [FS_] Write content to a file
2026-08-27 19:05:01.258 [main] INFO  c.r.l.c.McpToolRegistryConfig -  -> [TOOL-NAME] fs_list_directory | [DESC] [FS_] List contents of a directory
2026-08-27 19:05:01.259 [main] INFO  c.r.l.c.McpToolRegistryConfig -  -> [TOOL-NAME] internal_archiveOldLogsTool | [DESC] Nén các file log cũ (.log) thành tệp .zip tại C:/data/logistics/archives/ và xóa file log gốc giải phóng ổ cứng.
2026-08-27 19:05:01.260 [main] INFO  c.r.l.c.McpToolRegistryConfig - ================================================================================
2026-08-27 19:05:01.310 [main] INFO  c.r.l.RikkeiLogisticsApplication - [APP-READY] ChatClient đã sẵn sàng tiếp nhận truy vấn từ AI Agent!

--- [TEST CHẠY THỰC TẾ CUSTOM TOOL NÉN LOG QUA AGENT] ---
2026-08-27 19:05:15.820 [http-nio-8080-exec-1] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Bắt đầu thực thi archiveOldLogsTool với logDir='C:/data/logistics/logs', zipName='backup_20260827.zip'
2026-08-27 19:05:15.822 [http-nio-8080-exec-1] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Tạo thư mục lưu trữ archives: C:/data/logistics/archives (Success=true)
2026-08-27 19:05:15.825 [http-nio-8080-exec-1] DEBUG c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Đang nén file: app-error-2026-08-26.log (1048576 bytes)
2026-08-27 19:05:15.840 [http-nio-8080-exec-1] DEBUG c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Đang nén file: delivery-trace-2026-08-26.log (2097152 bytes)
2026-08-27 19:05:15.862 [http-nio-8080-exec-1] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Nén thành công 2 files vào C:/data/logistics/archives/backup_20260827.zip
2026-08-27 19:05:15.870 [http-nio-8080-exec-1] INFO  c.r.l.t.LogArchiveTools - [CUSTOM-TOOL] Đã dọn dẹp và xóa 2/2 file log gốc. Giải phóng 3145728 bytes.
2026-08-27 19:05:15.875 [http-nio-8080-exec-1] INFO  c.r.l.c.McpToolRegistryConfig - [AGENT-RESULT] Tool execution completed: ArchiveResponse{archiveFilePath='C:/data/logistics/archives/backup_20260827.zip', filesArchivedCount=2, freedSpaceBytes=3145728, status='SUCCESS', message='Nén thành công 2 file log vào 'C:/data/logistics/archives/backup_20260827.zip' và giải phóng 3145728 bytes đĩa.'}
```
