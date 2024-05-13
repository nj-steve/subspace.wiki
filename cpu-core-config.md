
Specify Exact CPU Cores for Plotting/Replotting
This option will override any custom logic that the subspace farmer might otherwise use. You can specify the plotting CPU cores by adding --plotting-cpu-cores, followed by the desired cores parameters. Cores should be listed as comma-separated values, with whitespace used to separate different thread pools or encoding instances. For example, --plotting-cpu-cores 0,1 2,3 will result in two sectors being encoded simultaneously, each using a pair of CPU cores.

Similarly, you can customize the replotting CPU cores using --replotting-cpu-cores, followed by arguments similar to those used in the --plotting-cpu-cores example above.

Note that setting --plotting-cpu-cores requires --replotting-cpu-cores to be configured with the same number of CPU core groups. If the --replotting-cpu-cores setting is omitted, the node will default to using the same thread pool as for plotting.

指定精确的 CPU 内核进行绘图/重新绘图
此选项将覆盖子空间农夫可能使用的任何自定义逻辑。您可以通过添加 --plotting-cpu-cores 并后跟所需的核心参数来指定绘图 CPU 核心。核心应以逗号分隔值的形式列出，并使用空格来分隔不同的线程池或编码实例。例如，--plotting-cpu-cores 0,1 2,3 将导致两个扇区同时编码，每个扇区使用一对 CPU 内核。

同样，您可以使用 --replotting-cpu-cores 自定义重新绘制 CPU 核心，后跟与上面 --plotting-cpu-cores 示例中使用的参数类似的参数。

请注意，设置 --plotting-cpu-cores 需要 --replotting-cpu-cores 配置相同数量的 CPU 核心组。如果省略 --replotting-cpu-cores 设置，节点将默认使用与绘图相同的线程池。