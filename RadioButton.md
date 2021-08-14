'''RadioButton''' - Displays an option that can be turned on or off.

== Properties ==
<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="even">
<td>Align</td>
<td>Gets or sets the align of control.</td>
</tr>
<tr class="even">
<td>Anchor</td>
<td>Gets or sets the anchor of control.</td>
</tr>
<tr class="even">
<td>BackColor</td>
<td>Gets or sets the background color of the form.</td>
</tr>
<tr class="even">
<td>BorderStyle</td>
<td>Gets or sets the border style of the control.</td>
</tr>
<tr class="odd">
<td>Checked</td>
<td>Gets or sets the checked state of the control.</td>
</tr>
<tr class="even">
<td>Enabled</td>
<td>Gets or sets a value (true/false) indicating whether the control can respond to user interaction.</td>
</tr>
<tr class="odd">
<td>Focused</td>
<td>Gets or sets a value (true/false) indicating whether the control has input focus.</td>
</tr>
<tr class="even">
<td>Font</td>
<td>Gets or sets the font for the control. Refer to the Font object.</td>
</tr>
<tr class="odd">
<td>Height</td>
<td>Gets or sets the height of the control.</td>
</tr>
<tr class="even">
<td>Handle</td>
<td>Gets the Windows handle (hwnd) of the control.</td>
</tr>
<tr class="even">
<td>Left</td>
<td>Gets or sets the distance, in pixels, between the left edge of the control and the left edge of its container's client area (normally the form).</td>
</tr>
<tr class="even">
<td>Locked</td>
<td>Gets or sets a value (true/false) indicating whether the control can be moved or resized.</td>
</tr>
<tr class="odd">
<td>Parent</td>
<td>Gets or sets the parent container of the control.</td>
</tr>
<tr class="odd">
<td>TabIndex</td>
<td>Gets or sets the position that the control occupies in the TAB position.</td>
</tr>
<tr class="even">
<td>TabStop</td>
<td>Gets or sets a value (true/false) indicating whether the user can use the TAB key to give focus to the control.</td>
</tr>
<tr class="odd">
<td>Tag</td>
<td>Gets or sets user defined text associated with the form.</td>
</tr>
<tr class="even">
<td>Text</td>
<td>Gets or sets the text (caption) associated with this form.</td>
</tr>
<tr class="odd">
<td>Top</td>
<td>Gets or sets the distance, in pixels, between the top edge of the control and the top edge of its container's client area (normally the form).</td>
</tr>
<tr class="odd">
<td>Visible</td>
<td>Gets or sets a value (true/false) indicating whether the control is displayed.</td>
</tr>
<tr class="even">
<td>Width</td>
<td>Gets or sets the width of the control.</td>
</tr>
</tbody>
</table>
== Methods ==
<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Hide</td>
<td>Conceals the control from the user.</td>
</tr>
<tr class="even">
<td>Refresh</td>
<td>Forces the form to invalidate its client area and immediately redraw itself and any child controls.</td>
</tr>
<tr class="odd">
<td>SelectNextControl</td>
<td>Moves the input control to the next (True) or previous (False) control in the tab order.</td>
</tr>
<tr class="even">
<td>SetBounds</td>
<td>Sets the bounds of the control to the specified location and size. SetBounds(left, top, width, height).</td>
</tr>
<tr class="odd">
<td>Show</td>
<td>Creates and displays the control to the user.</td>
</tr>
</tbody>
</table>
== Events ==
<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="even">
<td>OnClick</td>
<td>Occurs when the client area of the control is clicked.</td>
</tr>
<tr class="odd">
<td>OnDestroy</td>
<td>Occurs immediately before the control is about to be destroyed and all resources associated with it released.</td>
</tr>
<tr class="odd">
<td>OnGotFocus</td>
<td>Occurs when the control receives focus.</td>
</tr>
<tr class="even">
<td>OnLostFocus</td>
<td>Occurs when the control loses focus.</td>
</tr>
<tr class="odd">
<td>OnKeyDown</td>
<td>Occurs when a key is pressed while the control has focus.</td>
</tr>
<tr class="even">
<td>OnKeyPress</td>
<td>Occurs when a character, space or backspace key is pressed while the control has focus.</td>
</tr>
<tr class="odd">
<td>OnKeyUp</td>
<td>Occurs when a key is released while the control has focus.</td>
</tr>
<tr class="even">
<td>OnDblClick</td>
<td>Occurs when the control is double clicked by the mouse.</td>
</tr>
<tr class="odd">
<td>OnMouseDown</td>
<td>Occurs when the mouse pointer is over the control and a mouse button is pressed.</td>
</tr>
<tr class="even">
<td>OnMouseLeave</td>
<td>Occurs when the mouse pointer leaves the control.</td>
</tr>
<tr class="odd">
<td>OnMouseMove</td>
<td>Occurs when the mouse pointer is moved over the control.</td>
</tr>
<tr class="even">
<td>OnMouseUp</td>
<td>Occurs when the mouse pointer is over the control and a mouse button is released.</td>
</tr>
</tbody>
</table>

== See also ==
* [[CheckBox]]