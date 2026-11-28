# 轻记 NotePad

轻记 NotePad 是一个使用 Java  开发的原生 Android 记事本应用。项目基于 ContentProvider 和 SQLite 实现本地数据存储，并在老师提供的基础 NotePad 功能上进行了功能扩展。

项目 采用便签式首页设计，主要功能包括笔记时间戳、标题与正文搜索、自定义分类、便签式首页、计划目标、当天规划、图片笔记、主题设置、笔记排序、置顶以及带密码保护的私密笔记本。

## 一、课程基本要求完成情况

时间戳 规则：

- 首次创建笔记时记录创建时间和修改时间。
- 只有用户实际保存笔记时才更新最后修改时间。
- 仅打开笔记查看、进入图片预览或直接返回，不会更新时间戳。
- 如果修改后选择放弃修改，也不会更新时间戳。
- 置顶、分类筛选等非保存操作不会改变笔记时间。

相关实现：

- `NoteTextUtils.java`：统一格式化笔记时间。
- `EditorActivity.java`：保存笔记时写入最新时间。
- `NotesAdapter.java`：在笔记列表中显示时间戳。
- `NotePadProvider.java`：负责时间字段的 SQLite  持久化。

<img width="681" height="276" alt="image" src="https://github.com/user-attachments/assets/ac4cf1fd-0481-46f5-9c60-a3e2c99ab700" />


### 2. 添加笔记查询功能

已完成，支持根据标题或正文内容查询。

具体功能：

- 在笔记列表顶部提供搜索输入框。
- 输入关键词后直接查询当前分类中的笔记。
- 查询范围同时包含笔记标题和正文内容。
- 搜索结果实时更新，不需要额外点击搜索按钮。
- 支持在“所有笔记”中搜索普通笔记。
- 私密笔记本 拥有独立的搜索功能。
- “所有笔记”的搜索结果不会包含私密笔记本中的内容。

相关实现：

- `MainActivity.java`：根据标题和正文字段生成 SQLite 查询条件。
- `activity_main.xml`：提供搜索输入框和搜索结果列表。
- `NotePadProvider.java`：通过 ContentProvider 执行数据查询。

<img width="698" height="584" alt="image" src="https://github.com/user-attachments/assets/f17ba2df-0ec0-42bf-a7aa-b8c3f09ace58" />


## 二、课程附加功能完成情况

课程文档建议了多种附加功能。本项目结合实际情况完成了以下扩展功能。

### 1. UI 美化与便签式首页

已完成。

主要界面优化：

- 将首页设计为彩色便签式布局。
- 使用卡片式笔记列表，减少传统列表界面的生硬感。
- 分类以彩色便签方块的形式展示。
- 笔记列表展示标题、正文摘要、时间、分类和图片状态。
- 提供空笔记、空分类和搜索无结果状态。
- 编辑器 采用 Material Design 风格的输入框和按钮。
- 支持浅色模式、深色模式和跟随系统模式。
- 深色模式和浅色模式分别配置了适配的界面颜色。

相关实现：

- `HomeActivity.java`
- `MainActivity.java`
- `EditorActivity.java`
- `activity_home.xml`
- `activity_main.xml`
- `activity_editor.xml`
- `values/colors.xml`
- `values-night/colors.xml`

<img width="685" height="1204" alt="image" src="https://github.com/user-attachments/assets/f04e7ec0-61ba-42fc-b5f5-6c2a659ecf39" />


### 2. 记事本偏好设置

已完成。

偏好设置包括：

- 跟随系统主题。
- 固定使用浅色模式。
- 固定使用深色模式。
- 按最近编辑时间排序。
- 按最近创建时间排序。
- 按标题名称排序。

设置规则：

- 主题和排序设置保存在 SharedPreferences 中。
- 退出应用后设置不会丢失。
- 下次启动时继续使用上一次设置。
- 修改主题后，笔记列表、编辑器、首页和设置页面会同步切换主题。

相关实现：

- `PreferencesActivity.java`
- `NotePreferences.java`
- `NotePadApplication.java`

<img width="701" height="1047" alt="image" src="https://github.com/user-attachments/assets/fa16ff1b-d209-4c87-ba2a-ce4519ef8855" />


### 3. 笔记分类

已完成，并支持用户自定义分类。

基础分类：

- 未分类
- 学习
- 工作
- 生活
- 灵感

自定义分类功能：

- 用户可以创建自己的分类。
- 分类名称最多支持 12 个字符。
- 每个新分类会自动分配一种便签颜色。
- 用户可以点击首页分类便签查看该分类下的笔记。
- 在某个分类中新建笔记时，会自动使用当前分类。
- 编辑笔记时可以在已有分类之间切换。
- 编辑器中也可以直接新增分类。
- 分类较多时，分类选项会自动换行显示。
- 自定义分类保存在本地，重启应用后仍然存在。

相关实现：

- `Category.java`
- `CategoryPreferences.java`
- `CategoryDialogHelper.java`
- `HomeActivity.java`
- `EditorActivity.java`

<img width="707" height="289" alt="image" src="https://github.com/user-attachments/assets/bf79e576-0397-44ad-a186-373a857e2fdd" />


### 4. 笔记便签

已完成。

项目将课程文档中建议的“笔记便签”实现为便签式首页和便签卡片。

具体功能：

- 首页通过彩色便签展示分类。
- 分类便签显示分类名称和笔记数量。
- 点击分类便签可以进入该分类的笔记列表。
- 首页提供“计划目标”和“当天规划”两个可编辑便签。
- 计划目标用于记录长期目标和方向。
- 当天规划按照当前日期保存。
- 当天规划会在第二天自动切换为新的日期内容。
- 编辑后的目标和规划会显示在首页便签中。
- 普通笔记支持置顶，重要笔记可以优先显示。

相关实现：

- `activity_home.xml`
- `item_category_tile.xml`
- `item_planning_tile.xml`
- `PlanningStore.java`
- `PlanningEditorActivity.java`

<img width="657" height="626" alt="image" src="https://github.com/user-attachments/assets/66bc54d2-e564-4013-a77d-925130fd5966" />


### 5. 支持图片类型的笔记

已完成图片笔记功能。

具体功能：

- 用户可以从系统图片选择器为笔记添加图片。
- 图片会复制到应用私有目录，避免外部图片被移动后导致笔记图片失效。
- 笔记列表会显示“含图片”提示。
- 编辑器支持按原始比例显示图片，不会裁切图片内容。
- 添加图片后，正文输入区域仍然保留足够高度。
- 编辑器支持上下滚动，图片不会挤掉正文内容。
- 点击图片可以进入全屏查看。
- 全屏查看支持双指缩放。
- 全屏查看支持拖动图片。
- 全屏查看支持双击放大和双击恢复。
- 加载全屏图片时最高使用 4096 像素的显示尺寸，便于查看细节。

相关实现：

- `NoteImageStore.java`
- `ImagePreviewActivity.java`
- `ZoomableImageView.java`
- `EditorActivity.java`

<img width="684" height="1081" alt="image" src="https://github.com/user-attachments/assets/568f0866-ab72-4c68-8d1f-feef2654972b" />


### 6. 私密笔记本

已完成，这是本项目自行增加的扩展功能。

私密笔记本入口：

- 首页提供与普通分类相同的便签式入口。
- 私密笔记本便签右下角显示锁图标。
- 入口文字和状态会提示该笔记本已加密。
- 私密笔记本同样支持新建、编辑、删除、搜索、排序、置顶和图片附件。

密码设置与验证：

- 第一次进入时，要求用户设置并确认密码。
- 密码至少需要 4 个字符。
- 后续每次进入私密笔记本都需要输入密码。
- 输入错误密码时不会进入私密笔记列表。
- 密码只保存加盐哈希，不保存密码明文。
- 应用关闭并重新打开后，仍然需要使用密码解锁。

修改密码：

- 私密笔记本页面右上角菜单提供“修改私密密码”选项。
- 修改密码前必须验证当前密码。
- 新密码需要输入两次确认。
- 修改成功后，下一次进入必须使用最新密码。

隐私隔离：

- “所有笔记”不会显示私密笔记本中的笔记。
- 普通分类不会显示私密笔记本中的笔记。
- 普通搜索结果不会显示私密笔记内容。
- 私密笔记本拥有自己的独立搜索结果。
- 私密笔记图片同样保存在应用私有目录中。

相关实现：

- `PrivateNotebookActivity.java`
- `PrivatePasswordManager.java`
- `PrivatePasswordDialog.java`
- `activity_private_notebook.xml`
- `dialog_change_password.xml`

<img width="1912" height="1079" alt="image" src="https://github.com/user-attachments/assets/29d10a6f-48bc-4b9d-91a9-4e1f27cb2e59" />
<img width="694" height="803" alt="image" src="https://github.com/user-attachments/assets/2185f4cb-9b71-4c30-9355-b533aad2490d" />




## 三、课程建议但未实现的功能

以下功能在课程文档中作为建议功能出现，本项目没有实现：

| 建议功能 | 完成情况 | 说明 |
| --- | --- | --- |
| 导出笔记 | 未实现 | 当前仅支持在应用内部查看、编辑和保存 |
| 笔记云备份和恢复 | 未实现 | 项目定位为本地记事本，不连接网络服务 |
| 代办功能 | 未实现 | 已实现计划和当天规划便签，但没有完整的待办勾选系统 |
| 语音笔记 | 未实现 | 当前仅支持图片类型 |
| 视频笔记 | 未实现 | 当前仅支持图片类型 |
| 语音搜索 | 未实现 | 当前使用文字关键词搜索 |
| OCR 扫描 | 未实现 | 当前不能从图片中识别文字 |

## 四、技术实现

- 开发语言：Java
- 开发平台：Android
- 最低系统版本：Android 7.0（API 24）
- 本地数据库：SQLite
- 数据访问方式：ContentProvider
- 设置存储：SharedPreferences
- 图片存储：应用私有文件目录
- 界面组件：AndroidX、Material Components
- 图片交互：自定义 Matrix 缩放与拖动
- 私密密码：随机盐 + PBKDF2 哈希
- 构建工具：Gradle

### 主要数据结构

笔记表包含以下主要字段：

- `_id`：笔记编号
- `title`：笔记标题
- `note`：笔记正文
- `category`：笔记分类
- `image_path`：图片文件名
- `pinned`：是否置顶
- `created`：创建时间
- `modified`：最后保存时间

### 数据存储说明

- 笔记数据保存在 SQLite 数据库中。
- 分类信息保存在 SharedPreferences 中。
- 计划目标和当天规划保存在 SharedPreferences 中。
- 主题与排序设置保存在 SharedPreferences 中。
- 笔记图片保存在应用私有目录。
- 私密密码使用加盐哈希存储在本地。
- 系统自动备份已关闭。
- 应用当前不请求网络权限。

## 五、项目结构

```text
app/
├── src/main /java/com/example/notepad/
│   ├── HomeActivity.java
│   ├── MainActivity.java
│   ├── EditorActivity.java
│   ├── PlanningEditorActivity.java
│   ├── PrivateNotebookActivity.java
│   ├── PrivatePasswordManager.java
│   ├── PrivatePasswordDialog.java
│   ├── ImagePreviewActivity.java
│   ├── ZoomableImageView.java
│   ├── NotePadProvider.java
│   ├── NotePad.java
│   ├── Note.java
│   ├── NotesAdapter.java
│   ├── NoteTextUtils.java
│   ├── CategoryPreferences.java
│   ├── CategoryDialogHelper.java
│   ├── PlanningStore.java
│   ├── NoteImageStore.java
│   └── PreferencesActivity.java
├── src/main/res/
│   ├── layout/
│   ├── drawable/
│   ├── menu/
│   ├── values/
│   └── values-night/
└── build.gradle.kts
```

## 六、构建与运行

1. 使用 Android Studio 打开项目根目录。
2. 等待 Gradle Sync 完成。
3. 选择 Android 7.0 或更高版本的模拟器或真机。
4. 点击 Run 运行应用。

也可以在 Windows PowerShell 中构建调试 APK：

```powershell
.\gradlew.bat :app:assembleDebug
```

构建完成后，APK 输出位置为：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 七、项目特点总结

本项目完成了课程要求中的两个基本功能，并至少完成以下扩展功能：

1. UI 美化与便签式首页。
2. 偏好设置与主题切换。
3. 自定义笔记分类。
4. 笔记便签、计划目标和当天规划。
5. 图片笔记与全屏缩放查看。
6. 带密码设置、解锁和修改密码功能的私密笔记本。

其中私密笔记本为本项目自主增加的特色扩展功能，支持密码保护、修改密码，并将私密内容从“所有笔记”和普通分类中隔离。
————————————————
版权声明：本文为CSDN博主「泽986」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/2402_88029119/article/details/171051587
