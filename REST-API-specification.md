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
    <th>input arguments</th>
    <th>return arguments</th>
</tr>

<tr>
    <td>GET</td>
    <td>/</td>
    <td>return help page</td>
    <td></td>
    <td>text/html</td>
</tr>
<tr>
    <td>GET</td>
    <td>/trips</td>
    <td>Return a list of trips</td>
    <td></td>
    <td>text/json list of id:string</td>
</tr>
<tr>
    <td>PUT</td>
    <td>/trips</td>
    <td>Generate new trip</td>
    <td>trip_object<br>(containing suggested trip_id)</td>
    <td>text/json trip_id:string</td>
</tr>

<tr>
    <td>GET</td>
    <td>/trips/{trip}</td>
    <td>Get trip info</td>
    <td></td>
    <td>trip_object</td>
</tr>
<tr>
    <td>POST</td>
    <td>/trips/{trip}</td>
    <td>Update trip</td>
    <td>trip_object</td>
    <td></td>
</tr>
<tr>
    <td>DELETE</td>
    <td>/trips/{trip}</td>
    <td>Remove trip</td>
    <td></td>
    <td></td>
</tr>

<tr>
    <td>GET</td>
    <td>/trips/{trip}/persons</td>
    <td>return a list of persons</td>
    <td></td>
    <td>text/json list of id:string</td>
</tr>
<tr>
    <td>PUT</td>
    <td>/trips/{trip}/persons</td>
    <td>add a person</td>
    <td>person_object<br>(fails if id already exist)</td>
    <td></td>
</tr>
<tr>
    <td>POST</td>
    <td>/trips/{trip}/persons/{person}</td>
    <td>Update person</td>
    <td>person_object</td>
    <td></td>
</tr>
<tr>
    <td>DELETE</td>
    <td>/trips/{trip}/persons/{person}</td>
    <td>Remove person</td>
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
