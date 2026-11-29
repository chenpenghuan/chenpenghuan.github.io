# IntelliJ IDEA macOS 内置插件精简与 DMG 打包手册

## 适用范围

- 在目标 Mac 上使用能运行的 JetBrains 官方 IntelliJ IDEA macOS 原包。Apple 芯片选 arm64，Intel 选 x86_64。macOS 最低版本由所选 IDEA 构建决定。
- 本手册提供两种清理方式。完整的 `IU-263.7307.353` 可以复用文末 76 项清单。其他构建应先导出该版本的插件清单，再按插件 ID 自选。脚本要求原包使用本文支持的二进制索引格式及产品清单结构，发现不匹配会退出。
- 本机重做只需要一份原版应用和 Python 3。命令使用 macOS 自带工具及 zsh，工作路径、构建号和架构由当前机器确定。验证使用空白的临时配置。
- 修改后使用本地临时签名。跨 Mac 使用时，按目标 Mac 的架构选原包并在该机重做。直接传输自制 DMG 时，目标 Mac 的 Gatekeeper 或组织管理策略仍可能限制打开。

在同一个「终端」窗口逐节执行。先运行 `zsh` 进入 zsh，再运行 `python3 --version` 确认 Python 3 可用。若系统提示安装命令行工具，可执行 `xcode-select --install`，安装后再确认 Python 3，也可以使用 [Python 官方 macOS 安装包](https://www.python.org/downloads/macos/)。为副本和镜像预留约 10 GiB 可用空间。每节通过后进入下一节。

## 一、选择原包并复制到临时目录

1. 准备一份官方原版 `IntelliJ IDEA.app`。可以打开 JetBrains 官方 DMG，把其中的应用复制到本机文件夹。已经安装完整原版时，也可以直接将该应用作为来源。
2. 将下方 `SOURCE` 改为原包实际位置。Finder 中可选中应用，按 `⌥⌘C` 复制完整路径，再粘贴到引号内。接下来只修改临时目录中的副本，原包作为恢复来源。
3. 粘贴下面整段。它会检查本机架构、应用启动器和签名，并显示工作目录。遇到架构不匹配时，重新取得与本机匹配的官方原包。签名校验失败时应优先重新取得原包；只有能确认来源可信、构建号和目录结构完全匹配时，才可按第四节「源包初始签名异常」处理。

```zsh
SOURCE="/Applications/IntelliJ IDEA.app"
WORK="$(mktemp -d /private/tmp/idea-slim.XXXXXX)"
APP="$WORK/stage/IntelliJ IDEA.app"
ARCH="$(uname -m)"
if [ "$(sysctl -n hw.optional.arm64 2>/dev/null)" = 1 ]; then
  ARCH=arm64
fi
(
  set -e
  command -v python3
  DESCRIPTION="$(file -b "$SOURCE/Contents/MacOS/idea")"
  printf '本机 %s，原包 %s\n' "$ARCH" "$DESCRIPTION"
  case "$DESCRIPTION" in
    *"$ARCH"*) ;;
    *) printf '原包架构与本机不匹配。\n' >&2; exit 1 ;;
  esac
  df -h "$WORK"
  codesign --verify --deep --strict "$SOURCE"
  mkdir "$WORK/stage" "$WORK/mount"
  ditto "$SOURCE" "$APP"
  ln -s /Applications "$WORK/stage/Applications"
  printf '工作目录 %s\n' "$WORK"
)
```

本次验证中曾遇到一种例外：原包目录完整、构建号和架构都匹配，但 `codesign --verify` 报 `invalid signature`，`spctl` 报内部错误。传输或复制方式可能破坏签名，但仅凭这个现象不能证明包内文件可信。来源不明的应用不要绕过校验；确认为可信官方包后，可保留原包，在临时副本中继续清理和本地签名，并把空白配置启动验证结果作为是否交付的依据。

## 二、检查索引并导出插件清单

粘贴下面整段。第一条命令把脚本写入临时目录。最后两条命令会检查副本，并生成 `$WORK/plugins.tsv`。这一节只读取副本里的索引和产品清单。

```zsh
cat > "$WORK/clean.py" <<'PY'
import argparse
import io
import json
import re
import shutil
import struct
import sys
import xml.etree.ElementTree as ET
from pathlib import Path, PurePosixPath

parser = argparse.ArgumentParser()
parser.add_argument("work", type=Path)
mode = parser.add_mutually_exclusive_group()
mode.add_argument("--preset-doc", type=Path)
mode.add_argument("--remove-ids", type=Path)
args = parser.parse_args()
contents = args.work / "stage/IntelliJ IDEA.app/Contents"
plugins = contents / "plugins"
manifest = contents / "Resources/product-info.json"
index = plugins / "plugin-classpath.txt"
info = json.loads(manifest.read_text(encoding="utf-8"))
build = info.get("buildNumber", "")
if info.get("productCode") != "IU" or not re.fullmatch(r"[0-9]+(?:\.[0-9]+)+", build):
    raise SystemExit("需要 macOS IntelliJ IDEA IU 原包及有效的构建号")
if not all(isinstance(info.get(key), list) for key in ("layout", "bundledPlugins", "modules")):
    raise SystemExit("产品清单结构不受支持")
if not index.is_file():
    raise SystemExit("原包没有本流程支持的 plugin-classpath.txt")
original_ids = set(info["bundledPlugins"])

raw = index.read_bytes()
stream = io.BytesIO(raw)

def read(size):
    value = stream.read(size)
    if len(value) != size:
        raise ValueError("插件索引提前结束")
    return value

def number(fmt):
    return struct.unpack(fmt, read(struct.calcsize(fmt)))[0]

def utf():
    return read(number(">H")).decode()

if read(1) != b"\x03":
    raise SystemExit("此索引格式不受支持，请保留原包并通过 IDEA 设置禁用插件")
read(number(">I"))
header = raw[:stream.tell()]
count = number(">H")
records = {}
folders = set()
for _ in range(count):
    start = stream.tell()
    jar_count = number(">H")
    folder = utf()
    descriptor = ET.fromstring(read(number(">I")))
    jars = [utf() for _ in range(jar_count)]
    plugin_id = descriptor.findtext("id") or descriptor.findtext("name")
    if (not plugin_id or plugin_id in records or folder in folders
            or folder in {"", ".", ".."} or "/" in folder or "\\" in folder):
        raise SystemExit(f"索引的插件 ID 或目录重复、缺失或不合法: {folder}")
    if not (plugins / folder).is_dir() or (plugins / folder).is_symlink():
        raise SystemExit(f"插件目录不是独立的本地目录: {folder}")
    if any(PurePosixPath(jar).is_absolute() or ".." in PurePosixPath(jar).parts
           or not (plugins / folder / jar).is_file() for jar in jars):
        raise SystemExit(f"索引引用了无法验证的 JAR: {folder}")
    records[plugin_id] = (folder, descriptor, raw[start:stream.tell()])
    folders.add(folder)
if stream.tell() != len(raw):
    raise SystemExit("索引尾部存在无法识别的数据")

if args.preset_doc is None and args.remove_ids is None:
    print("插件 ID\t目录\t产品清单中列出")
    for plugin_id, (folder, _, _) in sorted(records.items()):
        selectable = "yes" if plugin_id in original_ids else "no"
        print(f"{plugin_id}\t{folder}\t{selectable}")
    print(f"IU-{build}，索引共 {count} 条", file=sys.stderr)
    raise SystemExit(0)

if args.preset_doc is not None:
    document = args.preset_doc.read_text(encoding="utf-8")
    section = document.rsplit("\n## 已删除插件清单\n", 1)
    if len(section) != 2:
        raise SystemExit("找不到本文末尾的 76 项清单")
    rows = re.findall(r"^\| [^|]+ \| `([\w.-]+)` \| `([\w.-]+)` \|$", section[1], re.M)
    expected = dict(rows)
    if (build, count, len(original_ids), len(rows), len(expected)) != (
        "263.7307.353", 162, 164, 76, 76
    ):
        raise SystemExit("76 项方案需要 IU-263.7307.353 的完整原包和本文完整清单")
    for plugin_id, folder in expected.items():
        if plugin_id not in records or records[plugin_id][0] != folder:
            raise SystemExit(f"目标插件的索引目录不符: {plugin_id}")
    ids = set(expected)
else:
    ids = {
        line.strip()
        for line in args.remove_ids.read_text(encoding="utf-8").splitlines()
        if line.strip() and not line.lstrip().startswith("#")
    }

if not ids:
    raise SystemExit("没有填入待移除的插件 ID")
unknown = ids - (original_ids & records.keys())
if unknown:
    raise SystemExit(f"这些 ID 在该原包的索引和产品清单中无法同时确认: {sorted(unknown)}")
required = {"com.intellij", "com.intellij.java", "org.jetbrains.idea.maven", "Git4Idea"}
if ids & required:
    raise SystemExit(f"本流程保留平台、Java、Maven 和 Git: {sorted(ids & required)}")

targets = {records[plugin_id][0] for plugin_id in ids}
removed_names = set(ids)
for plugin_id in ids:
    _, descriptor, _ = records[plugin_id]
    removed_names.update(m.attrib["value"] for m in descriptor.findall("module"))
    removed_names.update(m.attrib["name"] for m in descriptor.findall("content/module"))

def removed_path(path):
    parts = PurePosixPath(path).parts
    return len(parts) > 1 and parts[0] == "plugins" and parts[1] in targets

layout = []
for entry in info["layout"]:
    paths = entry.get("classPath", [])
    remaining = [path for path in paths if not removed_path(path)]
    if not remaining and (paths or entry["name"] in removed_names):
        continue
    layout.append({**entry, "classPath": remaining} if remaining != paths else entry)
removed_names.difference_update(entry["name"] for entry in layout)
info["layout"] = layout
info["bundledPlugins"] = [name for name in info["bundledPlugins"] if name not in ids]
info["modules"] = [name for name in info["modules"] if name not in removed_names]
if ids & {entry["name"] for entry in layout if entry["kind"] == "plugin"}:
    raise SystemExit("产品布局仍包含待删除的插件")

kept = [record for plugin_id, (_, _, record) in records.items() if plugin_id not in ids]
manifest.write_text(json.dumps(info, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
index.write_bytes(header + struct.pack(">H", len(kept)) + b"".join(kept))
for folder in sorted(targets):
    shutil.rmtree(plugins / folder)
if original_ids - set(info["bundledPlugins"]) != ids or any((plugins / d).exists() for d in targets):
    raise SystemExit("清理后的目录或产品清单与预期不符")
(args.work / "removed.json").write_text(json.dumps(sorted(ids)) + "\n", encoding="utf-8")
print(f"IU-{build}，索引记录 {count} → {len(kept)}，已删除 {len(ids)} 个插件")
PY
python3 "$WORK/clean.py" "$WORK" > "$WORK/plugins.tsv" && open -e "$WORK/plugins.tsv"
```

## 三、选定清单并清理副本

任选一种方式执行。清理后要改选插件时，从第一节重新创建副本。

### 方式 A：使用已验证的 76 项

使用构建 `IU-263.7307.353` 的完整原包。在 Finder 选中当前 Markdown 文件并按 `⌥⌘C`，把它的绝对路径填入 `DOC`，再运行下面两行。预期输出索引 `162 → 86`，移除 76 项。

```zsh
DOC="/填入当前 Markdown 文件的绝对路径.md"
python3 "$WORK/clean.py" "$WORK" --preset-doc "$DOC"
```

### 方式 B：按目标构建自选

1. 在 `plugins.tsv` 中核对插件 ID，选第三列为 `yes` 的插件。先在未修改的 IDEA 中禁用想删的插件并重启，检查常用功能；若 IDEA 提示有其他插件依赖它，先调整清理清单。
2. 下例只选 Eclipse Interoperability。将这里的 `org.jetbrains.idea.eclipse` 换成目标构建中确认过的插件 ID，每行一个，保存后运行。终端会显示该次实际移除数量。

```zsh
cat > "$WORK/remove-ids.txt" <<'IDS'
org.jetbrains.idea.eclipse
IDS
python3 "$WORK/clean.py" "$WORK" --remove-ids "$WORK/remove-ids.txt"
```

## 四、签名并用空白配置验证启动

1. 重新签名。若临时副本继承了官方下载的隔离标记，本命令仅处理该副本。原版应用仍保留其原始签名及属性。

```zsh
(
  set -e
  test -s "$WORK/removed.json"
  codesign --force --deep --sign - "$APP"
  if xattr -r "$APP" | grep -Fq 'com.apple.quarantine'; then
    xattr -dr com.apple.quarantine "$APP"
  fi
  codesign --verify --deep --strict --verbose=2 "$APP"
)
```

2. 先写入插件加载校验器。它会确认待移除的 ID 未加载，并确认 Java、Maven、Git 可加载。

```zsh
cat > "$WORK/verify.py" <<'PY'
import json
import sys
from pathlib import Path

check, removed = map(Path, sys.argv[1:])
result = json.loads((check / "bundled.json").read_text())
log_path = check / "log/idea.log"
log = log_path.read_text()
loaded = next((line for line in log.splitlines() if "Loaded bundled plugins:" in line), "")
required = {"com.intellij.java", "org.jetbrains.idea.maven", "Git4Idea"}
removed_ids = set(json.loads(removed.read_text()))
if (required - set(result["plugins"]) or removed_ids & set(result["plugins"])
        or any(f"({plugin}," not in loaded for plugin in required)):
    raise SystemExit(f"插件加载结果与预期不符，请检查 {log_path}")
markers = ("Problems found while loading plugins", "NoClassDefFoundError", "ClassNotFoundException")
if any(marker in log for marker in markers):
    raise SystemExit(f"发现插件依赖或类加载异常，请检查 {log_path}")
print("Java、Maven、Git 已加载，所选插件未加载")
PY
```

3. 执行下面整段。验证用的配置、缓存、日志和插件目录都在 `$WORK`，无需已有的 JetBrains 用户目录。

```zsh
(
  set -e
  CHECK="$(mktemp -d "$WORK/verify.XXXXXX")"
  mkdir "$CHECK"/{config,system,log,plugins}
  cp "$APP/Contents/bin/idea.vmoptions" "$CHECK/idea.vmoptions"
  printf '%s\n' \
    "-Didea.config.path=$CHECK/config" \
    "-Didea.system.path=$CHECK/system" \
    "-Didea.log.path=$CHECK/log" \
    "-Didea.plugins.path=$CHECK/plugins" \
    "-Didea.initially.ask.config=never" >> "$CHECK/idea.vmoptions"
  printf '验证日志在 %s\n' "$CHECK"
  IDEA_VM_OPTIONS="$CHECK/idea.vmoptions" "$APP/Contents/MacOS/idea" listBundledPlugins \
    > "$CHECK/bundled.json" 2> "$CHECK/launcher.stderr"
  python3 "$WORK/verify.py" "$CHECK" "$WORK/removed.json"
  touch "$WORK/startup.ok"
)
```

### 源包初始签名异常

如果第一节在 `codesign --verify --deep --strict "$SOURCE"` 处以 `invalid signature (code or signature have been modified)` 退出，而 `spctl` 同时报 `internal error in Code Signing subsystem`，先不要处理未知来源的应用。只有已经确认原包来自 JetBrains 官方渠道、文件未经过人工修改，并核对以下信息与目标构建一致后，才使用本方法：

```zsh
file -b "$SOURCE/Contents/MacOS/idea"
/usr/libexec/PlistBuddy -c 'Print :CFBundleVersion' "$SOURCE/Contents/Info.plist"
python3 -c 'import json,sys; d=json.load(open(sys.argv[1])); print(d["productCode"], d["buildNumber"])' \
  "$SOURCE/Contents/Resources/product-info.json"
codesign -dv --verbose=4 "$SOURCE" 2>&1
```

确认可信且构建一致后，可以只跳过原包初始签名检查，继续创建临时副本；后续所有修改仍只发生在 `$APP`，最终文件必须通过本地签名和空白配置启动验证。

```zsh
(
  set -e
  test ! -e "$APP"
  mkdir -p "$WORK/stage" "$WORK/mount"
  ditto "$SOURCE" "$APP"
  ln -s /Applications "$WORK/stage/Applications"
  printf '已保留签名异常的原包，并创建临时副本 %s\n' "$APP"
)
```

### 验证环境禁止 Unix socket

若 `listBundledPlugins` 立即失败，`launcher.stderr` 包含以下栈而不是插件类加载错误，说明当前执行环境可能禁止绑定 Unix domain socket：

```text
java.net.SocketException: Operation not permitted
  at java.base/sun.nio.ch.UnixDomainSockets.bind0(Native Method)
  at com.intellij.platform.ide.bootstrap.DirectoryLock.tryListen(DirectoryLock.java:280)
```

先使用独立 Python 进程确认环境限制：

```zsh
CHECK="$(mktemp -d "$WORK/verify-socket.XXXXXX")"
python3 -c 'import os,socket,sys; p=sys.argv[1]; s=socket.socket(socket.AF_UNIX); s.bind(p); s.close(); os.unlink(p); print("Unix socket bind: OK")' \
  "$CHECK/socket-test"
```

这条测试也返回 `PermissionError: [Errno 1] Operation not permitted` 时，属于宿主环境限制。不要把 `-Djava.vm.vendor=OpenJDK` 当作解决办法，JBR 会保留自身的 `java.vm.vendor`。可以用下面的验证专用类覆盖目录锁，在全新的空白配置中继续检查插件加载；它不会修改或重新打包应用本身。

```zsh
(
set -e
mkdir -p "$CHECK"/{config,system,log,plugins,class-override}
cp "$APP/Contents/bin/idea.vmoptions" "$CHECK/idea.vmoptions"
printf '%s\n' \
  "-Didea.config.path=$CHECK/config" \
  "-Didea.system.path=$CHECK/system" \
  "-Didea.log.path=$CHECK/log" \
  "-Didea.plugins.path=$CHECK/plugins" \
  "-Didea.initially.ask.config=never" >> "$CHECK/idea.vmoptions"
cat > "$CHECK/DirectoryLock.java" <<'JAVA'
package com.intellij.platform.ide.bootstrap;

import com.intellij.ide.CliResult;
import java.nio.file.Path;
import java.util.List;
import java.util.function.Function;

public final class DirectoryLock {
  public DirectoryLock(
      Path configDir,
      Path systemDir,
      Function<List<String>, CliResult> processor) {
  }

  public CliResult lockOrActivate(Path projectDir, List<String> args) {
    return null;
  }

  public void dispose() {
  }
}
JAVA
JBR="$APP/Contents/jbr/Contents/Home"
"$JBR/bin/java" -m jdk.compiler/com.sun.tools.javac.Main \
  -cp "$APP/Contents/lib/intellij.platform.ide.bootstrap.jar:$APP/Contents/lib/intellij.platform.ide.core.jar" \
  -d "$CHECK/class-override" "$CHECK/DirectoryLock.java"
printf '%s\n' "-Xbootclasspath/a:$CHECK/class-override" >> "$CHECK/idea.vmoptions"
IDEA_VM_OPTIONS="$CHECK/idea.vmoptions" "$APP/Contents/MacOS/idea" listBundledPlugins \
  > "$CHECK/bundled.json" 2> "$CHECK/launcher.stderr"
python3 "$WORK/verify.py" "$CHECK" "$WORK/removed.json"
touch "$WORK/startup.ok"
)
```

这里必须使用应用自带 JBR 的 `jdk.compiler` 模块编译。系统命令行 `javac` 可能是旧版 JDK，读取 IDEA 的 Java 25 类文件时会提示 `class file has wrong version 69.0, should be 61.0`。类覆盖和 `-Xbootclasspath/a` 只用于本次空白配置验收，不能复制回应用，也不能代替正常 Mac 桌面环境中的实际启动检查。

### 其他验证失败

先读该次目录下的 `launcher.stderr` 和 `log/idea.log`。遇到缺失依赖时，将被依赖项从删除名单撤回，再从第一节重做。若原包不支持 `listBundledPlugins` 或索引结构不受支持，可在 IDEA 的 `Settings → Plugins` 中禁用相应插件；给其他 Mac 使用时，在目标机重复设置即可。

## 五、打包并核验 DMG

1. 自定义 `OUT_DIR` 或使用默认的「下载」目录。根据副本的构建及本机架构生成文件名。启动验证通过后才执行打包。

```zsh
OUT_DIR="$HOME/Downloads"
BUILD="$(python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["buildNumber"])' \
  "$APP/Contents/Resources/product-info.json")"
DMG="$WORK/IntelliJ IDEA IU-$BUILD $ARCH slim.dmg"
OUTPUT="$OUT_DIR/${DMG:t}"
test -f "$WORK/startup.ok" && test -d "$OUT_DIR" && \
  hdiutil create -srcfolder "$WORK/stage" -volname "IntelliJ IDEA $BUILD" \
    -fs HFS+ -format UDZO -imagekey zlib-level=6 "$DMG"
```

2. 校验和通过后只读挂载，再核对应用签名、产品清单、插件索引、插件目录和 Applications 链接。通过后将 DMG 保存到输出目录。若目标文件已经存在，先改 `OUTPUT` 再执行本段。

```zsh
(
  set -e
  hdiutil verify "$DMG"
  hdiutil attach -readonly -nobrowse -noverify -mountpoint "$WORK/mount" "$DMG"
  trap 'hdiutil detach "$WORK/mount"' EXIT
  MOUNTED="$WORK/mount/IntelliJ IDEA.app"
  test "$(readlink "$WORK/mount/Applications")" = /Applications
  codesign --verify --deep --strict "$MOUNTED"
  cmp "$APP/Contents/Resources/product-info.json" "$MOUNTED/Contents/Resources/product-info.json"
  cmp "$APP/Contents/plugins/plugin-classpath.txt" "$MOUNTED/Contents/plugins/plugin-classpath.txt"
  diff <(cd "$APP/Contents/plugins" && find . -maxdepth 1 -type d | LC_ALL=C sort) \
       <(cd "$MOUNTED/Contents/plugins" && find . -maxdepth 1 -type d | LC_ALL=C sort)
  hdiutil detach "$WORK/mount"
  trap - EXIT
  if [ -e "$OUTPUT" ] || [ -L "$OUTPUT" ]; then
    printf '目标文件已存在，请改 OUTPUT 路径后重试。\n' >&2
    exit 1
  fi
  mv "$DMG" "$OUTPUT"
  ls -lh "$OUTPUT"
)
```

## 六、安装、验收与恢复

1. 保存工作并按 `⌘Q` 正常退出原 IDEA。如果「应用程序」里已有 `IntelliJ IDEA.app`，将它改名为 `IntelliJ IDEA 更新前.app` 或移到备份目录，保留完整应用包。
2. 双击验证通过的 DMG，将 `IntelliJ IDEA.app` 拖到镜像里的 `Applications` 快捷方式。复制完后从 Finder 的「应用程序」打开新应用。若系统安全策略阻止启动，回到官方原包或在允许本地构建的 Mac 上使用本流程。
3. 在 `Settings → Plugins → Installed → Bundled` 搜索此次移除的插件，确认它们已从内置列表消失。打开一个常用项目，检查 Java、Maven 和 Git。然后在 Finder 中弹出镜像。
4. 需要回滚时，先退出 IDEA，再将精简版移出「应用程序」。把第 1 步保留的原应用改回 `IntelliJ IDEA.app` 并打开。也可以从对应架构的 JetBrains 官方 DMG 重新复制原应用。IDEA 的原用户设置会继续生效，恢复文件后需要使用哪项插件，就在 `Settings → Plugins` 中启用该项。
5. 安装和验收完成后，可运行 `open "$WORK"` 找到工作目录，再从 Finder 删除临时副本。升级 IDEA 后以新构建重新导出清单并测试。

## 76 项方案的验证记录

2026-11-29 在 Apple 芯片 Mac 上验证 `IU-263.7307.353`（2026.3.0.1）。移除约 699.6 MiB 的插件文件，目录数 162 → 86，产品清单插件条目 164 → 88。精简应用约 3.8 GiB，压缩 DMG 约 1.32 GiB。76 项方案用空白配置通过启动、签名和 DMG 挂载校验，自选方案也用同一构建实测通过。Intel 及其他 IDEA 构建需按前面的步骤在目标环境验证。

同日补充处理时又遇到两个非打包问题：完整原包和构建号匹配，但初始签名为 `invalid signature`；受限执行环境禁止 Unix socket，导致 `DirectoryLock.tryListen` 在插件加载前失败。分别按第四节的「源包初始签名异常」和「验证环境禁止 Unix socket」处理后，本地重新签名及空白配置插件加载验证均通过。

## 已删除插件清单

目录均相对于 `Contents/plugins`。下表也由清理脚本读取。

| 插件 | 插件 ID | 目录 |
| --- | --- | --- |
| Database Tools and SQL | `com.intellij.database` | `DatabaseTools` |
| Jakarta EE: Persistence (JPA) | `com.intellij.javaee.jpa` | `JPA` |
| Jakarta EE: Web/Servlets | `com.intellij.javaee.web` | `JavaeeWeb` |
| AOP Pointcut Language | `com.intellij.aop` | `aopCommon` |
| Dev Containers | `org.jetbrains.plugins.docker.gateway` | `clouds-docker-gateway` |
| Kubernetes | `com.intellij.kubernetes` | `clouds-kubernetes` |
| Cron Expressions | `com.intellij.cron` | `cron` |
| Flyway | `com.intellij.flyway` | `flyway` |
| Remote Development Gateway | `com.jetbrains.gateway` | `gateway-plugin` |
| Hibernate | `com.intellij.hibernate` | `hibernate` |
| Jakarta EE: Application Servers | `com.intellij.javaee.app.servers.integration` | `javaee-app-servers-impl` |
| Tomcat and TomEE | `Tomcat` | `javaee-appServers-tomcat` |
| Jakarta EE: Bean Validation | `com.intellij.beanValidation` | `javaee-beanValidation` |
| Jakarta EE: Contexts and Dependency Injection (CDI) | `com.intellij.cdi` | `javaee-cdi` |
| Jakarta EE: Messaging (JMS) | `com.intellij.javaee.extensions` | `javaee-extensions` |
| Jakarta EE: Data | `com.intellij.javaee.jakarta.data` | `javaee-jakarta-data` |
| Jakarta EE: RESTful Web Services (JAX-RS) | `com.jetbrains.restWebServices` | `javaee-jax-rs` |
| JVM Persistence Frameworks | `com.intellij.persistence` | `javaee-persistence-impl` |
| Reverse Engineering | `com.intellij.javaee.reverseEngineering` | `javaee-reverseEngineering` |
| Karma | `Karma` | `karma` |
| Less | `org.jetbrains.plugins.less` | `less` |
| Micronaut | `com.intellij.micronaut` | `micronaut` |
| Next.js | `intellij.nextjs` | `nextjs` |
| Node.js | `NodeJS` | `nodeJS` |
| Node.js Remote Interpreter | `org.jetbrains.plugins.node-remote-interpreter` | `nodeJS-remoteInterpreter` |
| In-Editor Performance Hints | `com.intellij.LineProfiler` | `profiler-lineProfiler` |
| Quarkus | `com.intellij.quarkus` | `quarkus` |
| SSH Remote Run | `org.jetbrains.plugins.remote-run` | `remoteRun` |
| Sass | `org.jetbrains.plugins.sass` | `sass-plugin` |
| Spring Cloud | `com.intellij.spring.cloud` | `spring-boot-cloud` |
| Spring Initializr | `com.intellij.spring.boot.initializr` | `spring-boot-initializr` |
| Spring Data | `com.intellij.spring.data` | `spring-data-plugin` |
| Spring Messaging | `com.intellij.spring.messaging` | `spring-messaging` |
| Spring Modulith | `com.intellij.spring.modulith` | `spring-modulith` |
| Spring Web | `com.intellij.spring.mvc` | `spring-mvc-plugin` |
| Spring Security | `com.intellij.spring.security` | `spring-security` |
| Styled Components & Styled JSX | `com.deadlock.scsyntax` | `styled-components` |
| Tailwind CSS | `com.intellij.tailwindcss` | `tailwindcss` |
| FTP/SFTP/WebDAV Connectivity | `com.jetbrains.plugins.webDeployment` | `webDeployment` |
| Refactor-X | `Refactor-X` | `xml-refactoring` |
| Docker | `Docker` | `clouds-docker-impl` |
| Chinese (Simplified) Language Pack | `com.intellij.zh` | `localization-zh` |
| Japanese Language Pack | `com.intellij.ja` | `localization-ja` |
| Korean Language Pack | `com.intellij.ko` | `localization-ko` |
| Backup and Sync | `com.intellij.settingsSync` | `settingsSync` |
| Configuration Script | `com.intellij.configurationScript` | `configurationScript` |
| Copyright | `com.intellij.copyright` | `copyright` |
| EditorConfig | `org.editorconfig.editorconfigjetbrains` | `editorconfig-plugin` |
| Angular | `AngularJS` | `angular-plugin` |
| ESLint | `intellij.javascript.eslint` | `javascript-eslint` |
| JavaScript and TypeScript | `JavaScript` | `javascript-plugin` |
| JavaScript Debugger | `JavaScriptDebugger` | `javascript-debugger` |
| JavaScript Intention Power Pack | `JSIntentionPowerPack` | `javascript-intentions` |
| JSHint | `jshint` | `javascript-jshint` |
| Polymer & Web Components | `com.intellij.plugins.webcomponents` | `webComponents` |
| Prettier | `intellij.prettierJS` | `prettierJS` |
| React | `com.intellij.react` | `react-plugin` |
| Stylelint | `com.intellij.stylelint` | `stylelint` |
| TSLint | `tslint` | `tslint` |
| Vite | `intellij.vitejs` | `vitejs` |
| Vue.js | `org.jetbrains.plugins.vue` | `vuejs-plugin` |
| Webpack | `intellij.webpack` | `webpack` |
| Eclipse Keymap | `com.intellij.plugins.eclipsekeymap` | `keymap-eclipse` |
| NetBeans Keymap | `com.intellij.plugins.netbeanskeymap` | `keymap-netbeans` |
| Visual Studio Keymap | `com.intellij.plugins.visualstudiokeymap` | `keymap-visualStudio` |
| Remote Development | `com.jetbrains.remoteDevelopment` | `remdev-plugin` |
| Remote Development Server | `com.jetbrains.remoteDevServer` | `remote-dev-server` |
| Station | `com.jetbrains.station` | `station-plugin` |
| OpenAPI Specifications | `com.intellij.swagger` | `swagger` |
| PostCSS | `org.intellij.plugins.postcss` | `postcss-plugin` |
| GitHub | `org.jetbrains.plugins.github` | `vcs-github` |
| JetBrains OS Integration | `com.intellij.platform.daemon` | `platform-daemon-plugin` |
| LSP Connection Manager | `com.intellij.lsp.ui` | `lsp-ui-plugin` |
| Shared Indexes | `intellij.indexing.shared.core` | `indexing-shared` |
| Liquibase | `com.intellij.liquibase` | `liquibase` |
| Eclipse Interoperability | `org.jetbrains.idea.eclipse` | `eclipse` |
