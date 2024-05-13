This will provide you with metrics and insights regarding plotting performance.<br/>
<code>./subspace-farmer benchmark audit /path/to/your/plot</code>

There is a second command available, which helps you determine how much time your farmer has after auditing to provide proof.<br/>
<code>./subspace-farmer benchmark prove /path/to/your/plot</code>

Each farmer has ~4 seconds to audit and prove, so depending on how fast auditing is, the remaining time will be used for proving. Proving performance doesn’t depend on the plot size.

If an environment does not have enough time for the proving step, a message such as this is logged by the farmer:

<code>Proving for solution skipped due to farming time limit slot=6723846 sector_index=46</code>