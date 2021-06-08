Go to the **Main View**

# Step 1 : Review Wave settings

Open the existing waves. Choose the waves you want to execute and ensure that every checked command are commands you want to launch (Commands inserted with the safe parameter unchecked will not be automatically executed)

![edit_wave](uploads/803423ce0473d9a6a52557ad31964c84/wave_edit.png)

# Step 2 : Review Intervals settings

Add a Interval in this wave or modify an existing one.

![interval_review](uploads/e142db758463645a67c617cf2385f43e/interval_review.png)

# Step 3 : Review Scopes settings

Add scopes objects or remove unwanted ones.

![insert_scope](uploads/5166a880054647e800f57ac8ca447d91/insert_scope.png)

# Step 4 : Review Auto Extend Scope settings in the Settings tab menu

![settings](uploads/ad89d77e9898da1a7f280d20cc32b720/settings.png)

# Step 5 : Review workers and registered tools

Open the **"Scan"** tab menu

![scan](uploads/2a16a51b624d845040081fdb5fbe926b/scan.png)

Every worker running will appear there. The set of tools installed on one worker will appear below there hostname.
A "validation" mark will be in front of workers by default. It means they will be used for auto scan.
If for some reasons you do not want a docker to be used for your current audit, double click on it. It will be unusable for your current database and a red cross will replace the validation mark. Double click on it again to reinclude it.

# Step 6 : Launch automatic scan

Finally, click the **Start scanning** button.

Tools respecting the limits will be launch according to available spots and priorities.
You can stop this auto scan at any time (This will prevent running new tools) by clicking the **Stop Scanning** button.
