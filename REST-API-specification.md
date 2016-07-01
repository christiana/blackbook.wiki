<body>
Black Book REST API
<p>
Arguments are passed using JSON format.
</p>

<table border=\"1\">
<tr>
    <th>method</th>
    <th>resource</th>
    <th>description</th>
    <th>arguments</th>
</tr>

<tr>
    <td>GET</td>
    <td>/</td>
    <td>return help page</td>
    <td>text/html</td>
</tr>
<tr>
    <td>GET</td>
    <td>/trips</td>
    <td>Return a list of trips</td>
    <td>text/json list of id:string</td>
</tr>
<tr>
    <td>PUT</td>
    <td>/trips</td>
    <td>Generate new trip</td>
    <td>Input: {trip_object}, containing suggested trip_id.<br>Return json {trip_id:string} </td>
</tr>

<tr>
    <td>GET</td>
    <td>/trips/{trip}</td>
    <td>Get trip info</td>
    <td>text/json trip_object</td>
</tr>
<tr>
    <td>POST</td>
    <td>/trips/{trip}</td>
    <td>Update trip</td>
    <td>(json dict)</td>
</tr>
<tr>
    <td>DELETE</td>
    <td>/trips/{trip}</td>
    <td>Remove trip</td>
    <td></td>
</tr>
<tr>
    <td>GET</td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td>GET</td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td>GET</td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td>GET</td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td>GET</td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td>GET</td>
    <td></td>
    <td></td>
    <td></td>
</tr>

</table>









<table border=\"1\">
<tr>
    <th>object</th>
    <th>description</th>
    <th>contents</th>
</tr>

trip_object:
        json dict: id, name, date, description
<tr>
    <td>trip_object</td>
    <td>One trip</td>
    <td>id, name, date, description :string</td>
</tr>
<tr>
    <td>person_object</td>
    <td>One person in the context of a trip. Name, weight (how much of the total should be paid by the person), balance (how much should the person pay or get back).</td>
    <td>text/json: id, name, weight, balance.<br>Balance is readonly</td>
</tr>
<tr>
    <td></td>
    <td></td>
    <td></td>
</tr>

</table>


</body>
