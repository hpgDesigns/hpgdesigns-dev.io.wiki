These are the new audio constants for the new audio system.

<table>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p><strong>audio_old_system</strong></p></td>
<td><p>the legacy sound system is in use</p></td>
</tr>
<tr class="even">
<td><p><strong>audio_new_system</strong></p></td>
<td><p>the new sound system is in use</p></td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td><table>
<tbody>
<tr class="odd">
<td><p><strong>audio_falloff_exponent_distance</strong></p></td>
<td><p>gain = (listener_distance / reference_distance) ^ (-falloff_factor)</p></td>
</tr>
<tr class="even">
<td><p><strong>audio_falloff_exponent_distance_clamped</strong></p></td>
<td><p>distance = clamp(listener_distance, reference_distance, maximum_distance)<br />
gain = (distance / reference_distance) ^ (-falloff_factor)</p></td>
</tr>
<tr class="odd">
<td><p><strong>audio_falloff_inverse_distance</strong></p></td>
<td><p>gain = reference_distance / (reference_distance + falloff_factor * (listener_distance – reference_distance))</p></td>
</tr>
<tr class="even">
<td><p><strong>audio_falloff_inverse_distance_clamped</strong></p></td>
<td><p>distance = clamp(listener_distance, reference_distance, maximum_distance)<br />
gain = reference_distance / (reference_distance + falloff_factor * (distance – reference_distance))</p></td>
</tr>
<tr class="odd">
<td><p><strong>audio_falloff_linear_distance</strong></p></td>
<td><p>distance = min(distance, maximum_distance)<br />
gain = (1 – falloff_factor * (distance – reference_distance) / (maximum_distance – reference_distance))</p></td>
</tr>
<tr class="even">
<td><p><strong>audio_falloff_linear_distance_clamped</strong></p></td>
<td><p>distance = clamp(listener_distance, reference_distance, maximum_distance)<br />
gain = (1 – falloff_factor * (distance – reference_distance) / (maximum_distance – reference_distance))</p></td>
</tr>
<tr class="odd">
<td><p><strong>audio_falloff_none</strong></p></td>
<td><p>gain = 1</p></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>