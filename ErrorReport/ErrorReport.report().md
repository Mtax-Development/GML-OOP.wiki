<h3>Arguments</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Name<b></div></td>
        <td><div align="center"><b>Type<b></div></td>
        <td><div align="center"><b>Optional<b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>error_location?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">handle</a>:instance|<a href="Overview#data-type-listing">string</a>|<a href="Overview#data-type-listing">struct</a>|[]}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
    <tr>
        <td><div align="center"><code>error_detail?</code></div></td>
        <td><div align="center"><code>{<a href="Overview#data-type-listing">string</a>|<a href="Overview#data-type-listing">struct</a>:exception}</code></div></td>
        <td><div align="center">Yes</div></td>
    </tr>
</table>

<h3>Returns</h3>
<code>{<a href="ErrorReport">ErrorReport</a>.<a href="ErrorReport.ReportData">ReportData</a>}</code>

<h3>Description</h3>

Create an error report, log its data with the function assigned to the appropriate static constructor variable and return that data.
