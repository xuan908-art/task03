一、实验目的
掌握 Android 中列表控件、对话框和菜单的基本用法，理解 ListView 与 RecyclerView 两种列表实现方式的差异，学会用 XML 资源定义界面与菜单。
<img width="311" height="640" alt="image" src="https://github.com/user-attachments/assets/2cd06c58-8225-4c3f-a546-635f8d0667b4" />

二、实验内容与实现
实验1：ListView + SimpleAdapter 用`SimpleAdapter` （HashMap 数据 + from/to 映射）将6种动物的图片和名称绑定到 ListView；点击列表项弹出 Toast 提示选中项，并通过`NotificationChannel` +`NotificationCompat` 发送通知栏消息。
<img width="293" height="638" alt="image" src="https://github.com/user-attachments/assets/76672cc8-caa3-4b13-b5c5-35f8bd22250c" />

实验2：自定义 AlertDialog 通过`AlertDialog.Builder` 的`setView()` 加载自定义登录布局（橙色标题栏 + Username/Password 输入框），配 Cancel/Sign in 按钮，登录后 Toast 回显输入内容。关键点：自定义视图需先 inflate 再传入，对话框宽度用代码重新设置以铺满屏幕。
<img width="293" height="641" alt="image" src="https://github.com/user-attachments/assets/a05513bc-4b62-467e-9599-77da269d3f62" />

实验3：XML 定义选项菜单 在`res/menu/menu_exp3.xml` 中定义"字体大小（小10/中16/大20）、普通菜单项、字体颜色（红/黑）"三级结构；`onCreateOptionsMenu` 中`menuInflater.inflate()` 加载，`onOptionsItemSelected` 中按 id 分发处理，作用于可编辑的 EditText 测试文本。
<img width="320" height="644" alt="image" src="https://github.com/user-attachments/assets/529906db-88fa-4c6a-b234-2965b50950ee" />

实验4：ActionMode 上下文菜单 ListView 设置`CHOICE_MODE_MULTIPLE_MODAL` 并实现`MultiChoiceModeListener` ：长按进入 ActionMode，标题栏实时显示"n selected"，点击删除图标批量移除勾选项并`notifyDataSetChanged()` 刷新。
<img width="310" height="649" alt="image" src="https://github.com/user-attachments/assets/982f0c2e-ee2b-4a99-a388-7c4ad994d7f0" />

实验5：RecyclerView 自定义`Adapter + ViewHolder` （复用实验1的动物数据），`LinearLayoutManager` 纵向展示；单击 Toast 显示名称；"增加一条记录"按钮通过`notifyItemInserted()` 实现局部刷新并自动滚动到新项。体现了 RecyclerView 强制 ViewHolder 复用、支持精确通知更新的优势。
<img width="316" height="644" alt="image" src="https://github.com/user-attachments/assets/c740a451-1a66-4120-ae29-1f7c7cc6773f" />
<img width="311" height="643" alt="image" src="https://github.com/user-attachments/assets/6594a030-97a1-4ad7-a8b3-b5f662c72278" />
