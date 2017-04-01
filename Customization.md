# **Bhari Theme** Customization:

Here, Yo'll see all the Bhari Theme customizations. Below is the list of all possible customizations.

- [Font Awesome Support](https://github.com/maheshwaghmare/bhari/wiki/Customization#-scripts--styles--css--js-files-)
- [Debugging Assets ( Scripts & Styles )](https://github.com/maheshwaghmare/bhari/wiki/Customization#-scripts--styles--css--js-files-)

-----

## # Scripts & Styles ( CSS & JS files ):

To load website as fast as possible We load the combined & minified ( CSS & JS ) files.

>[NOTE: If you want to load unminified assets ( CSS & JS ) files then set 'SCRIPT_DEBUG' to true in your **wp-congig.php** file.]
>Copy below line and paste it in your wp-config.php file.
>`define( 'SCRIPT_DEBUG', true )`

Below is the list of assets which load **Bhari Theme** on **FRONT END** & on **BACK END**.

-----

### FRONTEND:

**CSS**
<table>
	<tbody><tr>
		<th colspan="2">define('SCRIPT_DEBUG', false)</th>
		<th colspan="2">define('SCRIPT_DEBUG', true)</th>
	</tr><tr>
		<th>Minified</th>
		<th>RTL</th>
		<th>Unminified</th>
		<th>RTL</th>
	</tr><tr>
		<td>style.min.css</td>
		<td>style.min-rtl.css</td>
		<td>style.css</td>
		<td>style-rtl.css</td>
	</tr><tr>
		<td>font-awesome.min.css</td>
		<td>-</td>
		<td>font-awesome.css</td>
		<td>-</td>
	</tr></tbody></table>

**JS**
<table>
	<tbody><tr>
		<th>define('SCRIPT_DEBUG', false)</th>
		<th>define('SCRIPT_DEBUG', true)</th>
	</tr><tr>
		<td rowspan="2">style.min.js</td>
		<td>navigation.js</td>
	</tr><tr>
		
<td>skip-link-focus-fix.js</td>
	</tr></tbody></table>

-----

### BACK END: ( /wp-admin/ &amp; /wp-admin/customize.php )

**CSS**

<table>
	<tbody><tr>
		<th>define('SCRIPT_DEBUG', false)</th>
		<th>define('SCRIPT_DEBUG', true)</th>
	</tr><tr>
		<th>Minified</th>
		<th>Unminified</th>
	</tr><tr>
		<td>editor-style.min.css</td>
		<td>editor-style.css</td>
	</tr>
	<tr>
		<td>customizer.min.css</td>
		<td>customizer.css</td>
	</tr>
	<tr>
		<td>customizer-control-slider.min.css</td>
		<td>customizer-control-slider.css</td>
	</tr>
	<tr>
		<td>jquery-ui-structure.min.css</td>
		<td>jquery-ui-structure.css</td>
	</tr>
	<tr>
		<td>jquery-ui-theme.min.css</td>
		<td>jquery-ui-theme.css</td>
	</tr>
</tbody></table>

**JS**
<table>
	<tbody>
	<tr>
		<th>define('SCRIPT_DEBUG', false)</th>
		<th>define('SCRIPT_DEBUG', true)</th>
	</tr><tr>
		<td>customizer.min.js</td>
		<td>customizer.js</td>
	</tr>
	<tr>
		<td>customizer-control-slider.min.js</td>
		<td>customizer-control-slider.js</td>
	</tr>
</tbody></table>