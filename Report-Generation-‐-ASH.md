# ASH Report For PROD/prod

</h1>
<p />
<table border="1" width="500" summary="This table displays information about the DB/Instance  for which the ASH report is generated.">
<tr><th class="awrbg" scope="col">DB Name</th><th class="awrbg" scope="col">DB Id</th><th class="awrbg" scope="col">Instance</th><th class="awrbg" scope="col">Inst num</th><th class="awrbg" scope="col">Release</th><th class="awrbg" scope="col">RAC</th><th class="awrbg" scope="col">Host</th></tr>
<tr><td class='awrnc'>PROD</td><td align="right" class='awrnc'>637830473</td><td class='awrnc'>prod</td><td align="right" class='awrnc'>1</td><td class='awrnc'>19.0.0.0.0</td><td class='awrnc'>NO</td><td class='awrnc'>localhost.localdomain</td></tr>
</table>
<p />
<p />
<table border="1" width="500" summary="This table displays the CPU and memory configuration of the DB/Instance">
<tr><th class="awrbg" scope="col">CPUs</th><th class="awrbg" scope="col">SGA Size</th><th class="awrbg" scope="col">Buffer Cache</th><th class="awrbg" scope="col">Shared Pool</th><th class="awrbg" scope="col">ASH Buffer Size</th><th class="awrbg" scope="col">In-memory Area Size</th></tr>
<tr><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>1,088M (100%)</td><td align="right" class='awrnc'>592M (54.4%)</td><td align="right" class='awrnc'>368M (33.8%)</td><td align="right" class='awrnc'>4.0M (0.4%)</td><td align="right" class='awrnc'>0.0M (0.0%)</td></tr>
</table>
<p />
<p />
<table border="1" width="500" summary="This table displays information about the ASH report  such as begin and end time, sample count">
<tr><th class="awrnobg" scope="col"></th><th class="awrbg" scope="col">Sample Time</th><th class="awrbg" scope="col">Data Source</th></tr>
<tr><td class='awrc'>Analysis Begin Time:</td><td align="right" class='awrc'>06-Mar-26 13:07:17</td><td align="center" class='awrc'>V$ACTIVE_SESSION_HISTORY</td></tr>
<tr><td class='awrnc'>Analysis End Time:</td><td align="right" class='awrnc'>06-Mar-26 14:07:30</td><td align="center" class='awrnc'>V$ACTIVE_SESSION_HISTORY</td></tr>
<tr><td class='awrc'>Elapsed Time:</td><td align="right" class='awrc'>      60.2 (mins) </td><td align="center" class='awrc'>&#160;</td></tr>
<tr><td class='awrnc'>Sample Count:</td><td align="right" class='awrnc'>        208</td><td class='awrnc'>&#160;</td></tr>
<tr><td class='awrc'>Average Active Sessions:</td><td align="right" class='awrc'>       0.06</td><td class='awrc'>&#160;</td></tr>
<tr><td class='awrnc'>Avg. Active Session per CPU:</td><td align="right" class='awrnc'>       0.03</td><td class='awrnc'>&#160;</td></tr>
<tr><td class='awrnc'>Report Target:</td><td align="right" class='awrnc'>None specified</td><td align="center" class='awrnc'>&#160;</td></tr>
</table>
<p />
<a class="awr" name="top"></a>
<h2 class="awr">
ASH Report
</h2>
<ul>
<li class="awr"><a class="awr" href="#101">Top Events</a></li>
<li class="awr"><a class="awr" href="#102">Load Profile</a></li>
<li class="awr"><a class="awr" href="#104">Top SQL</a></li>
<li class="awr"><a class="awr" href="#10380">Top PL/SQL</a></li>
<li class="awr"><a class="awr" href="#10390">Top Java</a></li>
<li class="awr"><a class="awr" href="#10391">Top Call Types</a></li>
<li class="awr"><a class="awr" href="#105">Top Sessions</a></li>
<li class="awr"><a class="awr" href="#106">Top Objects/Files/Latches</a></li>
<li class="awr"><a class="awr" href="#10200">Activity Over Time</a></li>
</ul>
<br /><a class="awr" href="#top">Back to Top</a><hr /><p />
<a class="awr" name="101"></a>
<h2 class="awr">
Top Events
</h2>
<ul>
<li class="awr"><a class="awr" href="#10010">Top User Events</a></li>
<li class="awr"><a class="awr" href="#10020">Top Background Events</a></li>
<li class="awr"><a class="awr" href="#10030">Top Event P1/P2/P3 Values</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10010"></a>
<h3 class="awr">Top User Events</h3>
<ul>
</ul>
<table border="1" summary="This table displays the top user events "><tr><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">Event Class</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>CPU + Wait for CPU</td><td class='awrc'>CPU</td><td align="right" class='awrc'>20.19</td><td align="right" class='awrc'>0.01</td></tr>
<tr><td scope="row" class='awrnc'>local write wait</td><td class='awrnc'>User I/O</td><td align="right" class='awrnc'>2.40</td><td align="right" class='awrnc'>0.00</td></tr>
<tr><td scope="row" class='awrc'>control file sequential read</td><td class='awrc'>System I/O</td><td align="right" class='awrc'>1.92</td><td align="right" class='awrc'>0.00</td></tr>
<tr><td scope="row" class='awrnc'>db file sequential read</td><td class='awrnc'>User I/O</td><td align="right" class='awrnc'>1.92</td><td align="right" class='awrnc'>0.00</td></tr>
<tr><td scope="row" class='awrc'>buffer busy waits</td><td class='awrc'>Concurrency</td><td align="right" class='awrc'>1.44</td><td align="right" class='awrc'>0.00</td></tr>
</table><p />
<a class="awr" href="#101">Back to Top Events</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10020"></a>
<h3 class="awr">Top Background Events</h3>
<ul>
</ul>
<table border="1" summary="Top Background Events"><tr><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">Event Class</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>CPU + Wait for CPU</td><td class='awrc'>CPU</td><td align="right" class='awrc'>27.40</td><td align="right" class='awrc'>0.02</td></tr>
<tr><td scope="row" class='awrnc'>control file sequential read</td><td class='awrnc'>System I/O</td><td align="right" class='awrnc'>10.58</td><td align="right" class='awrnc'>0.01</td></tr>
<tr><td scope="row" class='awrc'>log file parallel write</td><td class='awrc'>System I/O</td><td align="right" class='awrc'>4.33</td><td align="right" class='awrc'>0.00</td></tr>
<tr><td scope="row" class='awrnc'>ASM file metadata operation</td><td class='awrnc'>Other</td><td align="right" class='awrnc'>3.37</td><td align="right" class='awrnc'>0.00</td></tr>
<tr><td scope="row" class='awrc'>control file parallel write</td><td class='awrc'>System I/O</td><td align="right" class='awrc'>3.37</td><td align="right" class='awrc'>0.00</td></tr>
</table><p />
<a class="awr" href="#101">Back to Top Events</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10030"></a>
<h3 class="awr">Top Event P1/P2/P3 Values</h3>
<ul>
</ul>
<table border="1" summary="Top Event P1/P2/P3 Values"><tr><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">P1 Value, P2 Value, P3 Value</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Parameter 1</th><th class="awrbg" scope="col">Parameter 2</th><th class="awrbg" scope="col">Parameter 3</th></tr>
<tr><td scope="row" class='awrc'>control file sequential read</td><td align="right" class='awrc'>12.50</td><td align="right" class='awrc'>&quot;0&quot;,&quot;1&quot;,&quot;1&quot;</td><td align="right" class='awrc'>4.33</td>
<td class='awrc'>file#</td><td class='awrc'>block#</td><td class='awrc'>blocks</td></tr>
<tr><td scope="row" class='awrnc'><div class="hidden">control file sequential read</div></td><td align="right" class='awrnc'><div class="hidden">12.5</div></td><td align="right" class='awrnc'>&quot;0&quot;,&quot;17&quot;,&quot;1&quot;</td><td align="right" class='awrnc'>1.92</td>
<td class='awrnc'><div class="hidden">file#</div></td><td class='awrnc'><div class="hidden">block#</div></td><td class='awrnc'><div class="hidden">blocks</div></td></tr>
<tr><td scope="row" class='awrc'><div class="hidden">control file sequential read</div></td><td align="right" class='awrc'><div class="hidden">12.5</div></td><td align="right" class='awrc'>&quot;0&quot;,&quot;19&quot;,&quot;1&quot;</td><td align="right" class='awrc'>1.92</td>
<td class='awrc'><div class="hidden">file#</div></td><td class='awrc'><div class="hidden">block#</div></td><td class='awrc'><div class="hidden">blocks</div></td></tr>
<tr><td scope="row" class='awrnc'>buffer busy waits</td><td align="right" class='awrnc'>4.33</td><td align="right" class='awrnc'>&quot;7&quot;,&quot;2&quot;,&quot;13&quot;</td><td align="right" class='awrnc'>4.33</td>
<td class='awrnc'>file#</td><td class='awrnc'>block#</td><td class='awrnc'>class#</td></tr>
<tr><td scope="row" class='awrc'>control file parallel write</td><td align="right" class='awrc'>4.33</td><td align="right" class='awrc'>&quot;2&quot;,&quot;3&quot;,&quot;2&quot;</td><td align="right" class='awrc'>3.37</td>
<td class='awrc'>files</td><td class='awrc'>block#</td><td class='awrc'>requests</td></tr>
<tr><td scope="row" class='awrnc'>log file parallel write</td><td align="right" class='awrnc'>4.33</td><td align="right" class='awrnc'>&quot;2&quot;,&quot;2&quot;,&quot;2&quot;</td><td align="right" class='awrnc'>1.44</td>
<td class='awrnc'>files</td><td class='awrnc'>blocks</td><td class='awrnc'>requests</td></tr>
<tr><td scope="row" class='awrc'>db file sequential read</td><td align="right" class='awrc'>3.85</td><td align="right" class='awrc'>&quot;1&quot;,&quot;568&quot;,&quot;1&quot;</td><td align="right" class='awrc'>0.48</td>
<td class='awrc'>file#</td><td class='awrc'>block#</td><td class='awrc'>blocks</td></tr>
</table><p />
<a class="awr" href="#101">Back to Top Events</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="102"></a>
<h2 class="awr">
Load Profile
</h2>
<ul>
<li class="awr"><a class="awr" href="#10392">Top Containers</a></li>
<li class="awr"><a class="awr" href="#10100">Top Service/Module</a></li>
<li class="awr"><a class="awr" href="#10110">Top Client IDs</a></li>
<li class="awr"><a class="awr" href="#10120">Top SQL Command Types</a></li>
<li class="awr"><a class="awr" href="#10130">Top Phases of Execution</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10392"></a>
<h3 class="awr">Top Containers</h3>
<ul>
</ul>
<table border="1" summary="Top Containers"><tr><th class="awrbg" scope="col">Container Name</th><th class="awrbg" scope="col">Count</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>prod</td><td align="right" class='awrc'>208</td><td align="right" class='awrc'>100.00</td><td align="right" class='awrc'>0.06</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10100"></a>
<h3 class="awr">Top Service/Module</h3>
<ul>
</ul>
<table border="1" summary="Top Service/Module"><tr><th class="awrbg" scope="col">Service</th><th class="awrbg" scope="col">Module</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Action</th><th class="awrbg" scope="col">% Action</th></tr>
<tr><td class='awrc'>SYS$BACKGROUND</td><td class='awrc'>UNNAMED</td><td align="right" class='awrc'>44.71</td><td class='awrc'>UNNAMED</td><td align="right" class='awrc'>44.71</td></tr>
<tr><td class='awrnc'>SYS$USERS</td><td class='awrnc'>SQL*Plus</td><td align="right" class='awrnc'>19.71</td><td class='awrnc'>UNNAMED</td><td align="right" class='awrnc'>19.71</td></tr>
<tr><td class='awrc'><div class="hidden">SYS$USERS</div></td><td class='awrc'>sqlplus@localhost.localdomain (TNS V1-V3)</td><td align="right" class='awrc'>15.87</td><td class='awrc'>UNNAMED</td><td align="right" class='awrc'>15.87</td></tr>
<tr><td class='awrnc'>SYS$BACKGROUND</td><td class='awrnc'>KTSJ</td><td align="right" class='awrnc'>11.06</td><td class='awrnc'>KTSJ Slave</td><td align="right" class='awrnc'>11.06</td></tr>
<tr><td class='awrc'><div class="hidden">SYS$BACKGROUND</div></td><td class='awrc'>MMON_SLAVE</td><td align="right" class='awrc'>7.69</td><td class='awrc'>Automatic Report Flush</td><td align="right" class='awrc'>5.29</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10110"></a>
<h3 class="awr">Top Client IDs</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10120"></a>
<h3 class="awr">Top SQL Command Types</h3>
<ul>
<li class="awr"> 'Distinct SQLIDs' is the count of the distinct number of SQLIDs       with the given SQL Command Type found over all the ASH samples       in the analysis period</li>
</ul>
<table border="1" summary="Top SQL Command Types. . 'Distinct SQLIDs' is the count of the distinct number of SQLIDs with the given SQL Command Type found over all the ASH samples in the analysis period"><tr><th class="awrbg" scope="col">SQL Command Type</th><th class="awrbg" scope="col">Distinct SQLIDs</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>SELECT</td><td align="right" class='awrc'>32</td><td align="right" class='awrc'>21.63</td><td align="right" class='awrc'>0.01</td></tr>
<tr><td scope="row" class='awrnc'>INSERT</td><td align="right" class='awrnc'>6</td><td align="right" class='awrnc'>17.31</td><td align="right" class='awrnc'>0.01</td></tr>
<tr><td scope="row" class='awrc'>CREATE INDEX</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>4.81</td><td align="right" class='awrc'>0.00</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10130"></a>
<h3 class="awr">Top Phases of Execution</h3>
<ul>
</ul>
<table border="1" summary="Top Phases of Execution"><tr><th class="awrbg" scope="col">Phase of Execution</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>SQL Execution</td><td align="right" class='awrc'>34.62</td><td align="right" class='awrc'>0.02</td></tr>
<tr><td scope="row" class='awrnc'>Hard Parse</td><td align="right" class='awrnc'>9.13</td><td align="right" class='awrnc'>0.01</td></tr>
<tr><td scope="row" class='awrc'>Parse</td><td align="right" class='awrc'>9.13</td><td align="right" class='awrc'>0.01</td></tr>
<tr><td scope="row" class='awrnc'>PLSQL Execution</td><td align="right" class='awrnc'>4.33</td><td align="right" class='awrnc'>0.00</td></tr>
</table><p />
<a class="awr" href="#102">Back to Load Profile</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="104"></a>
<h2 class="awr">
Top SQL
</h2>
<ul>
<li class="awr"><a class="awr" href="#10300">Top SQL with Top Events</a></li>
<li class="awr"><a class="awr" href="#10305">Top SQL with Top Row Sources</a></li>
<li class="awr"><a class="awr" href="#10370">Top SQL using literals</a></li>
<li class="awr"><a class="awr" href="#10375">Top Parsing Module/Action</a></li>
<li class="awr"><a class="awr" href="#99997">Complete List of SQL Text</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10300"></a>
<h3 class="awr">Top SQL with Top Events</h3>
<ul>
</ul>
<table border="1" summary="Top SQL with Top Events"><tr><th class="awrbg" scope="col">SQL ID</th><th class="awrbg" scope="col">FullPlanhash</th><th class="awrbg" scope="col">Planhash</th><th class="awrbg" scope="col">Sampled # of Executions</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">Top Row Source</th><th class="awrbg" scope="col">% RwSrc</th><th class="awrbg" scope="col">SQL Text</th><th class="awrbg" scope="col">Container Name</th></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#4rk5yj5mgt4dk">4rk5yj5mgt4dk</a></td><td align="right" class='awrc'>1429445831</td><td align="right" class='awrc'>1731520519</td>
<td align="right" class='awrc'>1</td><td align="right" class='awrc'>8.17</td><td class='awrc'>CPU + Wait for CPU</td>
<td align="right" class='awrc'>5.77</td><td class='awrc'>LOAD TABLE CONVENTIONAL</td><td align="right" class='awrc'>5.29</td>
<td class='awrc'>** SQL Text Not Available **</td><td align="right" class='awrc'>prod</td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#14825hvrbda3r">14825hvrbda3r</a></td><td align="right" class='awrnc'>2288543670</td><td align="right" class='awrnc'>3957621981</td>
<td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>4.81</td><td class='awrnc'>KSV master wait</td>
<td align="right" class='awrnc'>0.96</td><td class='awrnc'>CREATE INDEX STATEMENT</td><td align="right" class='awrnc'>0.96</td>
<td class='awrnc'>** SQL Text Not Available **</td><td align="right" class='awrnc'>prod</td></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#5ruht7bss9wca">5ruht7bss9wca</a></td><td align="right" class='awrc'>3045010949</td><td align="right" class='awrc'>1236776825</td>
<td align="right" class='awrc'>2</td><td align="right" class='awrc'>4.81</td><td class='awrc'>local write wait</td>
<td align="right" class='awrc'>2.40</td><td class='awrc'>INSERT STATEMENT</td><td align="right" class='awrc'>2.40</td>
<td class='awrc'>** SQL Text Not Available **</td><td align="right" class='awrc'>prod</td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#6hnhqahphpk8n">6hnhqahphpk8n</a></td><td align="right" class='awrnc'>841285818</td><td align="right" class='awrnc'>486334127</td>
<td align="right" class='awrnc'>8</td><td align="right" class='awrnc'>3.85</td><td class='awrnc'>Sync ASM rebalance</td>
<td align="right" class='awrnc'>2.40</td><td class='awrnc'>FIXED TABLE - FULL</td><td align="right" class='awrnc'>2.40</td>
<td class='awrnc'>select free_mb from v$asm_disk...</td><td align="right" class='awrnc'>prod</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">6hnhqahphpk8n</div></td><td align="right" class='awrc'><div class="hidden">841285818</div></td><td align="right" class='awrc'><div class="hidden">486334127</div></td>
<td align="right" class='awrc'><div class="hidden">8</div></td><td align="right" class='awrc'><div class="hidden">3.84615384615384615384615384615384615385</div></td><td class='awrc'>ASM file metadata operation</td>
<td align="right" class='awrc'>1.44</td><td class='awrc'>FIXED TABLE - FULL</td><td align="right" class='awrc'>1.44</td>
<td class='awrc'></td><td align="right" class='awrc'><div class="hidden">prod</div></td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#6m794zr236gq6">6m794zr236gq6</a></td><td align="right" class='awrnc'>3045010949</td><td align="right" class='awrnc'>1236776825</td>
<td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>1.92</td><td class='awrnc'>CPU + Wait for CPU</td>
<td align="right" class='awrnc'>0.48</td><td class='awrnc'>LOAD TABLE CONVENTIONAL</td><td align="right" class='awrnc'>0.48</td>
<td class='awrnc'>** SQL Text Not Available **</td><td align="right" class='awrnc'>prod</td></tr>
</table><p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10305"></a>
<h3 class="awr">Top SQL with Top Row Sources</h3>
<ul>
</ul>
<table border="1" summary="Top SQL with Top Row Sources"><tr><th class="awrbg" scope="col">SQL ID</th><th class="awrbg" scope="col">FullPlanHash</th><th class="awrbg" scope="col">PlanHash</th><th class="awrbg" scope="col">Sampled # of Executions</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Row Source</th><th class="awrbg" scope="col">% RwSrc</th><th class="awrbg" scope="col">Top Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">SQL Text</th><th class="awrbg" scope="col">Container Name</th></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#4rk5yj5mgt4dk">4rk5yj5mgt4dk</a></td><td align="right" class='awrc'>1429445831</td><td align="right" class='awrc'>1731520519</td>
<td align="right" class='awrc'>1</td><td align="right" class='awrc'>8.17</td>
<td class='awrc'>LOAD TABLE CONVENTIONAL</td><td align="right" class='awrc'>5.29</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>5.29</td>
<td class='awrc'>** SQL Text Not Available **</td><td align="right" class='awrc'>prod</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">4rk5yj5mgt4dk</div></td><td align="right" class='awrnc'><div class="hidden">1429445831</div></td><td align="right" class='awrnc'><div class="hidden">1731520519</div></td>
<td align="right" class='awrnc'><div class="hidden">1</div></td><td align="right" class='awrnc'><div class="hidden">8.17307692307692307692307692307692307692</div></td>
<td class='awrnc'>INSERT STATEMENT</td><td align="right" class='awrnc'>2.40</td><td class='awrnc'>db file parallel read</td><td align="right" class='awrnc'>0.96</td>
<td class='awrnc'></td><td align="right" class='awrnc'><div class="hidden">prod</div></td></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#14825hvrbda3r">14825hvrbda3r</a></td><td align="right" class='awrc'>2288543670</td><td align="right" class='awrc'>3957621981</td>
<td align="right" class='awrc'>1</td><td align="right" class='awrc'>4.81</td>
<td class='awrc'>CREATE INDEX STATEMENT</td><td align="right" class='awrc'>3.85</td><td class='awrc'>KSV master wait</td><td align="right" class='awrc'>0.96</td>
<td class='awrc'>** SQL Text Not Available **</td><td align="right" class='awrc'>prod</td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#5ruht7bss9wca">5ruht7bss9wca</a></td><td align="right" class='awrnc'>3045010949</td><td align="right" class='awrnc'>1236776825</td>
<td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>4.81</td>
<td class='awrnc'>INSERT STATEMENT</td><td align="right" class='awrnc'>3.85</td><td class='awrnc'>local write wait</td><td align="right" class='awrnc'>2.40</td>
<td class='awrnc'>** SQL Text Not Available **</td><td align="right" class='awrnc'>prod</td></tr>
<tr><td align="right" class='awrc'><a class="awr" href="#6hnhqahphpk8n">6hnhqahphpk8n</a></td><td align="right" class='awrc'>841285818</td><td align="right" class='awrc'>486334127</td>
<td align="right" class='awrc'>8</td><td align="right" class='awrc'>3.85</td>
<td class='awrc'>FIXED TABLE - FULL</td><td align="right" class='awrc'>3.85</td><td class='awrc'>Sync ASM rebalance</td><td align="right" class='awrc'>2.40</td>
<td class='awrc'>select free_mb from v$asm_disk...</td><td align="right" class='awrc'>prod</td></tr>
<tr><td align="right" class='awrnc'><a class="awr" href="#6m794zr236gq6">6m794zr236gq6</a></td><td align="right" class='awrnc'>3045010949</td><td align="right" class='awrnc'>1236776825</td>
<td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>1.92</td>
<td class='awrnc'>INSERT STATEMENT</td><td align="right" class='awrnc'>0.96</td><td class='awrnc'>control file parallel write</td><td align="right" class='awrnc'>0.48</td>
<td class='awrnc'>** SQL Text Not Available **</td><td align="right" class='awrnc'>prod</td></tr>
</table><p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10370"></a>
<h3 class="awr">Top SQL using literals</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10375"></a>
<h3 class="awr">Top Parsing Module/Action</h3>
<ul>
</ul>
<table border="1" summary="Top Parsing Module/Action"><tr><th class="awrbg" scope="col">Module</th><th class="awrbg" scope="col">Action</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th></tr>
<tr><td class='awrc'>sqlplus@localhost.localdomain (TNS V1-V3)</td><td class='awrc'>&#160;</td><td align="right" class='awrc'>8.65</td>
<td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>7.69</td></tr>
</table><p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="99997"></a>
<p />
<h3 class="awr">Complete List of SQL Text</h3><p />
<table border="1" summary="This table displays the text of the SQL statements which have been
      referred to in the report">

<tr><th class="awrbg" scope="col">SQL Id</th><th class="awrbg" scope="col">SQL Text</th></tr>
<tr><td scope="row" class='awrc'><a class="awr" name="14825hvrbda3r"></a>14825hvrbda3r</td><td class='awrc'><pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext></td></tr>
<tr><td scope="row" class='awrnc'><a class="awr" name="4rk5yj5mgt4dk"></a>4rk5yj5mgt4dk</td><td class='awrnc'><pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext></td></tr>
<tr><td scope="row" class='awrc'><a class="awr" name="5ruht7bss9wca"></a>5ruht7bss9wca</td><td class='awrc'><pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext></td></tr>
<tr><td scope="row" class='awrnc'><a class="awr" name="6hnhqahphpk8n"></a>6hnhqahphpk8n</td><td class='awrnc'><pre_sqltext class="awr">select free_mb from v$asm_diskgroup_stat where name=:1</pre_sqltext></td></tr>
<tr><td scope="row" class='awrc'><a class="awr" name="6m794zr236gq6"></a>6m794zr236gq6</td><td class='awrc'><pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext></td></tr>
</table>
<p />
<a class="awr" href="#104">Back to Top SQL</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10380"></a>
<h3 class="awr">Top PL/SQL Procedures</h3>
<ul>
<li class="awr"> 'PL/SQL entry subprogram' represents the application's top-level        entry-point(procedure, function, trigger, package initialization       or RPC call) into PL/SQL. </li>
<li class="awr"> 'PL/SQL current subprogram' is the pl/sql subprogram being executed        at the point of sampling . If the value is 'SQL', it represents        the percentage of time spent executing SQL for the particular        plsql entry subprogram</li>
</ul>
<table border="1" summary="Top PL/SQL Procedures. . 'PL/SQL entry subprogram' represents the application's top-level entry-point(procedure, function, trigger, package initialization or RPC call) into PL/SQL.. 'PL/SQL current subprogram' is the pl/sql subprogram being executed at the point of sampling . If the value is 'SQL', it represents the percentage of time spent executing SQL for the particular plsql entry subprogram"><tr><th class="awrbg" scope="col">PLSQL Entry Subprogram</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">PLSQL Current Subprogram</th><th class="awrbg" scope="col">% Current</th><th class="awrbg" scope="col">Container Name</th></tr>
<tr><td scope="row" class='awrc'>SYS.DBMS_WORKLOAD_REPOSITORY.AWR_REPORT</td><td align="right" class='awrc'>11.06</td>
<td class='awrc'>SQL</td><td align="right" class='awrc'>9.13</td>
<td align="right" class='awrc'>prod</td></tr>
<tr><td scope="row" class='awrnc'>SYS.DBMS_AUTO_REPORT_INTERNAL.I_SAVE_REPORT</td><td align="right" class='awrnc'>5.29</td>
<td class='awrnc'>SQL</td><td align="right" class='awrnc'>5.29</td>
<td align="right" class='awrnc'>prod</td></tr>
<tr><td scope="row" class='awrc'>SYS.DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT#1</td><td align="right" class='awrc'>2.40</td>
<td class='awrc'>SQL</td><td align="right" class='awrc'>2.40</td>
<td align="right" class='awrc'>prod</td></tr>
</table><p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10390"></a>
<h3 class="awr">Top Java Workload</h3>

<p />
                  No data exists for this section of the report.
<p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10391"></a>
<h3 class="awr">Top Call Types</h3>
<ul>
</ul>
<table border="1" summary="Top Call Types"><tr><th class="awrbg" scope="col">Call Type</th><th class="awrbg" scope="col">Count</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Avg Active Sessions</th></tr>
<tr><td scope="row" class='awrc'>V8 Bundled Exec</td><td align="right" class='awrc'>44</td><td align="right" class='awrc'>21.15</td><td align="right" class='awrc'>0.01</td></tr>
<tr><td scope="row" class='awrnc'>LOB/FILE operations</td><td align="right" class='awrnc'>32</td><td align="right" class='awrnc'>15.38</td><td align="right" class='awrnc'>0.01</td></tr>
</table><p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="105"></a>
<h2 class="awr">
Top Sessions
</h2>
<ul>
<li class="awr"><a class="awr" href="#10310">Top Sessions</a></li>
<li class="awr"><a class="awr" href="#10320">Top Blocking Sessions</a></li>
<li class="awr"><a class="awr" href="#10330">Top Sessions running PQs</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10310"></a>
<h3 class="awr">Top Sessions</h3>
<ul>
<li class="awr"> '# Samples Active' shows the number of ASH samples in which the session        was found waiting for that particular event. The percentage shown       in this column is calculated with respect to wall clock time       and not total database activity. </li>
<li class="awr"> 'XIDs' shows the number of distinct transaction IDs sampled in ASH        when the session was waiting for that particular event </li>
<li class="awr"> For sessions running Parallel Queries, this section will NOT aggregate        the PQ slave activity into the session issuing the PQ. Refer to        the 'Top Sessions running PQs' section for such statistics.</li>
</ul>
<table border="1" summary="Top Sessions. . '# Samples Active' shows the number of ASH samples in which the session was found waiting for that particular event. The percentage shown in this column is calculated with respect to wall clock time and not total database activity.. 'XIDs' shows the number of distinct transaction IDs sampled in ASH when the session was waiting for that particular event. For sessions running Parallel Queries, this section will NOT aggregate the PQ slave activity into the session issuing the PQ. Refer to the 'Top Sessions running PQs' section for such statistics."><tr><th class="awrbg" scope="col">Sid, Serial#</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">User</th><th class="awrbg" scope="col">Program</th><th class="awrbg" scope="col"># Samples Active</th><th class="awrbg" scope="col">XIDs</th></tr>
<tr><td align="right" scope="row" class='awrc'>283,53217</td><td align="right" class='awrc'>19.71</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>7.69</td>
<td class='awrc'>U1</td><td class='awrc'>sqlplus@localh...n (TNS V1-V3)</td><td align="right" class='awrc'>16/3,613 [  0%]</td><td align="right" class='awrc'>4</td></tr>
<tr><td align="right" scope="row" class='awrnc'><div class="hidden">283,53217</div></td><td align="right" class='awrnc'><div class="hidden">19.71153846153846153846153846153846153846</div></td><td class='awrnc'>local write wait</td><td align="right" class='awrnc'>2.40</td>
<td class='awrnc'><div class="hidden">U1</div></td><td class='awrnc'><div class="hidden">sqlplus@localh...n (TNS V1-V3)</div></td><td align="right" class='awrnc'>5/3,613 [  0%]</td><td align="right" class='awrnc'>0</td></tr>
<tr><td align="right" scope="row" class='awrc'><div class="hidden">283,53217</div></td><td align="right" class='awrc'><div class="hidden">19.71153846153846153846153846153846153846</div></td><td class='awrc'>buffer busy waits</td><td align="right" class='awrc'>1.44</td>
<td class='awrc'><div class="hidden">U1</div></td><td class='awrc'><div class="hidden">sqlplus@localh...n (TNS V1-V3)</div></td><td align="right" class='awrc'>3/3,613 [  0%]</td><td align="right" class='awrc'>2</td></tr>
<tr><td align="right" scope="row" class='awrnc'>2, 4476</td><td align="right" class='awrnc'>12.02</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>12.02</td>
<td class='awrnc'>SYS</td><td class='awrnc'>oracle@localho...domain (PSP0)</td><td align="right" class='awrnc'>25/3,613 [  1%]</td><td align="right" class='awrnc'>0</td></tr>
<tr><td align="right" scope="row" class='awrc'>247, 2072</td><td align="right" class='awrc'>10.58</td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>5.77</td>
<td class='awrc'>SYS</td><td class='awrc'>oracle@localho...domain (CKPT)</td><td align="right" class='awrc'>12/3,613 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'><div class="hidden">247, 2072</div></td><td align="right" class='awrnc'><div class="hidden">10.57692307692307692307692307692307692308</div></td><td class='awrnc'>control file parallel write</td><td align="right" class='awrnc'>3.37</td>
<td class='awrnc'><div class="hidden">SYS</div></td><td class='awrnc'><div class="hidden">oracle@localho...domain (CKPT)</div></td><td align="right" class='awrnc'>7/3,613 [  0%]</td><td align="right" class='awrnc'>0</td></tr>
<tr><td align="right" scope="row" class='awrc'><div class="hidden">247, 2072</div></td><td align="right" class='awrc'><div class="hidden">10.57692307692307692307692307692307692308</div></td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>1.44</td>
<td class='awrc'><div class="hidden">SYS</div></td><td class='awrc'><div class="hidden">oracle@localho...domain (CKPT)</div></td><td align="right" class='awrc'>3/3,613 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'>69,50599</td><td align="right" class='awrnc'>7.69</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>6.73</td>
<td class='awrnc'>SYS</td><td class='awrnc'>sqlplus@localh...n (TNS V1-V3)</td><td align="right" class='awrnc'>14/3,613 [  0%]</td><td align="right" class='awrnc'>3</td></tr>
<tr><td align="right" scope="row" class='awrc'>278,58628</td><td align="right" class='awrc'>6.25</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>4.33</td>
<td class='awrc'>SYS</td><td class='awrc'>oracle@localho...domain (M000)</td><td align="right" class='awrc'>9/3,613 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'><div class="hidden">278,58628</div></td><td align="right" class='awrnc'><div class="hidden">6.25</div></td><td class='awrnc'>db file sequential read</td><td align="right" class='awrnc'>1.44</td>
<td class='awrnc'><div class="hidden">SYS</div></td><td class='awrnc'><div class="hidden">oracle@localho...domain (M000)</div></td><td align="right" class='awrnc'>3/3,613 [  0%]</td><td align="right" class='awrnc'>0</td></tr>
</table><p />
<a class="awr" href="#105">Back to Top Sessions</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10320"></a>
<h3 class="awr">Top Blocking Sessions</h3>
<ul>
<li class="awr"> Blocking session activity percentages are calculated with respect to        waits on enqueues, latches and &quot;buffer busy&quot; only  </li>
<li class="awr"> '% Activity' represents the load on the database caused by        a particular blocking session </li>
<li class="awr"> '# Samples Active' shows the number of ASH samples in which the        blocking session was found active. </li>
<li class="awr"> 'XIDs' shows the number of distinct transaction IDs sampled in ASH        when the blocking session was found active.</li>
</ul>
<table border="1" summary="Top Blocking Sessions. . Blocking session activity percentages are calculated with respect to waits on enqueues, latches and &quot;buffer busy&quot; only . '% Activity' represents the load on the database caused by a particular blocking session. '# Samples Active' shows the number of ASH samples in which the blocking session was found active.. 'XIDs' shows the number of distinct transaction IDs sampled in ASH when the blocking session was found active."><tr><th class="awrbg" scope="col">Blocking Sid (Inst)</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event Caused</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">User</th><th class="awrbg" scope="col">Program</th><th class="awrbg" scope="col"># Samples Active</th><th class="awrbg" scope="col">XIDs</th></tr>
<tr><td align="right" scope="row" class='awrc'>246,44892(     1)</td><td align="right" class='awrc'>2.88</td><td class='awrc'>local write wait</td><td align="right" class='awrc'>2.40</td>
<td class='awrc'>SYS</td><td class='awrc'>oracle@localho...domain (DBW0)</td><td align="right" class='awrc'>9/3,613 [  0%]</td><td align="right" class='awrc'>0</td></tr>
<tr><td align="right" scope="row" class='awrnc'>283,53217(     1)</td><td align="right" class='awrnc'>1.92</td><td class='awrnc'>buffer busy waits</td><td align="right" class='awrnc'>1.92</td>
<td class='awrnc'>U1</td><td class='awrnc'>sqlplus@localh...n (TNS V1-V3)</td><td align="right" class='awrnc'>41/3,613 [  1%]</td><td align="right" class='awrnc'>4</td></tr>
</table><p />
<a class="awr" href="#105">Back to Top Sessions</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10330"></a>
<h3 class="awr">Top Sessions running PQs</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#105">Back to Top Sessions</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="106"></a>
<h2 class="awr">
Top Objects/Files/Latches
</h2>
<ul>
<li class="awr"><a class="awr" href="#10340">Top DB Objects</a></li>
<li class="awr"><a class="awr" href="#10350">Top DB Files</a></li>
<li class="awr"><a class="awr" href="#10360">Top Latches</a></li>
</ul>
<a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10340"></a>
<h3 class="awr">Top DB Objects</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10350"></a>
<h3 class="awr">Top DB Files</h3>
<ul>
<li class="awr"> With respect to Cluster and User I/O events only.</li>
</ul>
<table border="1" summary="Top DB Files. . With respect to Cluster and User I/O events only."><tr><th class="awrbg" scope="col">File ID</th><th class="awrbg" scope="col">% Activity</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">% Event</th><th class="awrbg" scope="col">File Name</th><th class="awrbg" scope="col">Tablespace</th></tr>
<tr><td align="right" scope="row" class='awrc'>4</td><td align="right" class='awrc'>3.85</td><td class='awrc'>db file parallel read</td><td align="right" class='awrc'>1.44</td>
<td class='awrc'>+DATA/PROD/DATAFILE/undotbs1.259.1225992057</td><td class='awrc'>UNDOTBS1</td></tr>
<tr><td align="right" scope="row" class='awrnc'>3</td><td align="right" class='awrnc'>1.92</td><td class='awrnc'>db file sequential read</td><td align="right" class='awrnc'>1.44</td>
<td class='awrnc'>+DATA/PROD/DATAFILE/sysaux.258.1225992033</td><td class='awrnc'>SYSAUX</td></tr>
</table><p />
<a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<a class="awr" name="10360"></a>
<h3 class="awr">Top Latches</h3>

<p />
                  No data exists for this section of the report.
<p />
<a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
<a class="awr" name="10200"></a>
<h3 class="awr">Activity Over Time</h3>
<ul>
<li class="awr"> Analysis period is divided into smaller time slots </li>
<li class="awr"> Top 3 events are reported in each of those slots </li>
<li class="awr"> 'Slot Count' shows the number of ASH samples in that slot </li>
<li class="awr"> 'Event Count' shows the number of ASH samples waiting for    that event in that slot </li>
<li class="awr"> '% Event' is 'Event Count' over all ASH samples in the analysis period</li>
</ul>
<table border="1" summary="Activity Over Time. . Analysis period is divided into smaller time slots. Top 3 events are reported in each of those slots. 'Slot Count' shows the number of ASH samples in that slot. 'Event Count' shows the number of ASH samples waiting for that event in that slot. '% Event' is 'Event Count' over all ASH samples in the analysis period"><tr><th class="awrbg" scope="col">Slot Time (Duration)</th><th class="awrbg" scope="col">Slot Count</th><th class="awrbg" scope="col">Event</th><th class="awrbg" scope="col">Event Count</th><th class="awrbg" scope="col">% Event</th></tr>
<tr><td align="right" class='awrc'>13:07:17   (4.7 min)</td><td align="right" class='awrc'>5</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>3</td><td align="right" class='awrc'>1.44</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">13:07:17   (4.7 min)</div></td><td align="right" class='awrnc'><div class="hidden">5</div></td><td class='awrnc'>control file parallel write</td><td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>0.48</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:07:17   (4.7 min)</div></td><td align="right" class='awrc'><div class="hidden">5</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>0.48</td></tr>
<tr><td align="right" class='awrnc'>13:12:00   (6.0 min)</td><td align="right" class='awrnc'>4</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>0.96</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:12:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">4</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>2</td><td align="right" class='awrc'>0.96</td></tr>
<tr><td align="right" class='awrnc'>13:18:00   (6.0 min)</td><td align="right" class='awrnc'>4</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>3</td><td align="right" class='awrnc'>1.44</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:18:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">4</div></td><td class='awrc'>control file parallel write</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>0.48</td></tr>
<tr><td align="right" class='awrnc'>13:24:00   (6.0 min)</td><td align="right" class='awrnc'>5</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>4</td><td align="right" class='awrnc'>1.92</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:24:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">5</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>0.48</td></tr>
<tr><td align="right" class='awrnc'>13:30:00   (6.0 min)</td><td align="right" class='awrnc'>11</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>6</td><td align="right" class='awrnc'>2.88</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:30:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">11</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>3</td><td align="right" class='awrc'>1.44</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">13:30:00   (6.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">11</div></td><td class='awrnc'>db file sequential read</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>0.96</td></tr>
<tr><td align="right" class='awrc'>13:36:00   (6.0 min)</td><td align="right" class='awrc'>72</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>25</td><td align="right" class='awrc'>12.02</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">13:36:00   (6.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">72</div></td><td class='awrnc'>log file parallel write</td><td align="right" class='awrnc'>8</td><td align="right" class='awrnc'>3.85</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:36:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">72</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>7</td><td align="right" class='awrc'>3.37</td></tr>
<tr><td align="right" class='awrnc'>13:42:00   (6.0 min)</td><td align="right" class='awrnc'>34</td><td class='awrnc'>control file sequential read</td><td align="right" class='awrnc'>7</td><td align="right" class='awrnc'>3.37</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:42:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">34</div></td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>6</td><td align="right" class='awrc'>2.88</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">13:42:00   (6.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">34</div></td><td class='awrnc'>buffer busy waits</td><td align="right" class='awrnc'>4</td><td align="right" class='awrnc'>1.92</td></tr>
<tr><td align="right" class='awrc'>13:48:00   (6.0 min)</td><td align="right" class='awrc'>24</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>19</td><td align="right" class='awrc'>9.13</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">13:48:00   (6.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">24</div></td><td class='awrnc'>db file sequential read</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>0.96</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:48:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">24</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>0.48</td></tr>
<tr><td align="right" class='awrnc'>13:54:00   (6.0 min)</td><td align="right" class='awrnc'>33</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>21</td><td align="right" class='awrnc'>10.10</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">13:54:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">33</div></td><td class='awrc'>control file parallel write</td><td align="right" class='awrc'>2</td><td align="right" class='awrc'>0.96</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">13:54:00   (6.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">33</div></td><td class='awrnc'>control file sequential read</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>0.96</td></tr>
<tr><td align="right" class='awrc'>14:00:00   (6.0 min)</td><td align="right" class='awrc'>11</td><td class='awrc'>CPU + Wait for CPU</td><td align="right" class='awrc'>8</td><td align="right" class='awrc'>3.85</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">14:00:00   (6.0 min)</div></td><td align="right" class='awrnc'><div class="hidden">11</div></td><td class='awrnc'>oracle thread bootstrap</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>0.96</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">14:00:00   (6.0 min)</div></td><td align="right" class='awrc'><div class="hidden">11</div></td><td class='awrc'>control file sequential read</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>0.48</td></tr>
<tr><td align="right" class='awrnc'>14:06:00   (1.5 min)</td><td align="right" class='awrnc'>5</td><td class='awrnc'>CPU + Wait for CPU</td><td align="right" class='awrnc'>2</td><td align="right" class='awrnc'>0.96</td></tr>
<tr><td align="right" class='awrc'><div class="hidden">14:06:00   (1.5 min)</div></td><td align="right" class='awrc'><div class="hidden">5</div></td><td class='awrc'>control file parallel write</td><td align="right" class='awrc'>1</td><td align="right" class='awrc'>0.48</td></tr>
<tr><td align="right" class='awrnc'><div class="hidden">14:06:00   (1.5 min)</div></td><td align="right" class='awrnc'><div class="hidden">5</div></td><td class='awrnc'>control file sequential read</td><td align="right" class='awrnc'>1</td><td align="right" class='awrnc'>0.48</td></tr>
</table><p />
<br /><a class="awr" href="#top">Back to Top</a><p />
<p />
End of Report
</body></html>
[oracle@localhost ~]$
