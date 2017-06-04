### CSVLine
在介绍SCV读写工具之前，先来了解下CSVLine（行模型）。我们知道CSV是以逗号分隔的文本数据。如果遇到内容中有逗号时，使用双引号("")将内容包含起来，如：`"hello, world"`。如果遇到内容中包含双引号，则使用双引号再对其进行一次转义，如`hello ""tom""`。CSVLine对csv中的每一行数据进行描述，其提供了如下对外接口：
```java
    /**
     * 是否还有下一个token
     *
     * @return
     */
    boolean hasMore();

    /**
     * 返回下一个token
     *
     * @return
     */
    String nextToken();

    /**
     * 重置csv行状态
     * <ul>
     * <li>对于读模式状态，{@link #reset()}后可以从头开始读取</li>
     * <li>对于写模式状态，{@link #reset()}后会清空写入csv行中的数据，准备重新接收数据</li>
     * </ul>
     */
    void reset();
```

其中将每个单元格内容抽象为`token`，CSVLine本身是一个接口，其有两种具体实现：
1. ReadableCSVLine : 用于描述从csv文件中读取的行，其除了提供了CSVline的接口方法外，还提供了：
```java
    /**
    * 用于获取csv行的所有列的数据的字符串数组形式，注意该方法会使得读取指针指向csv行的最后。若需重新读取，请使用reset()进行读取状态重置
    */
    public String[] tokens();
```
2. WritableCSVLine : 用于描述即将写入csv的行，其除了提供了CSVline的接口方法外，还提供了：
```java
    /**
     * 增加一个token
     *
     * @param token
     */
    public void appendToken(Object token);

    /**
     * 返回csv行对应的可写字符串
     *
     * @return
     */
    public String getFormattedTokensStr();

```
在写入内容时，可以每次调用`appendToken`来将要写入的内容附加到CSV行中。每行的内容附加完成后，调用`getFormattedTokensStr`即可得到最终写入csv文件的格式数据。

后面的读写工具主要操作CSV的可读和可写模型，来完成csv的读取和写入。
### CSVReader
1. 构造方式:通过输入流和编码即可完成CSV读取器的构造，具体如下：
```java
public CSVReader(InputStream stream, Charset charset);
```

2. API
```
    /**
     * 返回下一个csv行，如没有更多内容时返回<code>null</code>
     *
     * @return 下一个csv行或<code>null</code>
     */
    public ReadableCSVLine nextCSVLine() throws IOException 

    /**
     * 关闭csv资源
     */
    public void close()
```
若需要读取所有的CSV内容，则可以一直读取到nextCSVLine()方法返回`null`为止。

### CSVWriter
1. 构造方式
```java
    /**
     * 构建csv writer
     *
     * @param stream csv文件输出流
     */
    public CSVWriter(OutputStream stream, Charset charset);
```

2. API

```java
    /**
     * 写入CSV行
     * @param csvLine
     * @throws IOException
     */
    public void write(WritableCSVLine csvLine) throws IOException;

    /**
     * 刷新缓冲区
     * @throws IOException
     */
    public void flush() throws IOException;

    /**
     * 关闭写入
     * @throws IOException
     */
    public void close() throws IOException();
```