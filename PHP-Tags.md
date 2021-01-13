Only use the following tags:
* `<?php ... ?>`
* `<?= ... ?>` (shortcut for `<php echo ... ?>`)

Do NOT use any of the deprecated tags:
* `<% ... %>`
* `<%= ... >` (was also a shortcut for `<php echo ... ?>`)
* `<? ... ?>`
* `<script language="php"> ... </script>`
* `<? ... ?>`

No matter what, a closing PHP tag (`?>`) **must** be present before any HTML or the page will not parse correctly. Files containing PHP must **not** leave out a closing PHP tag (`?>`) at the end of the file.

All files must include an opening (`<?php` or `<?=`) and closing (`?>`) PHP tag before any `echo` statements or HTML or else the page will not parse correctly.