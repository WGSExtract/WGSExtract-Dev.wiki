Focused mostly on the UI issues of adding a button.  Clearly, there are internal checks that need to be performed as well.

In mainwindow.py, need to add a def button_xxxxxx () routine to be the target for a button selection.  Key is should end with the resume_main_window() call. Construct the needed command and pass to run_bash_script.  Mote the unique, shorter string you use as the first parameter.  

If any UI there, use wgse.lang.lstr[] for i18n. Make sure to add an entry to the languages.xlsx file. Do a "save as" .csv and make sure to specify the pipe ('|') character as the separator. Always guarantee the English version is present. Pay attention to the file specifications and whether they need to be quoted and/or in the native OS path format. It is important to add any new string defined in a use of wgse.lang.lstr[] to languages.xlsx and then generate a new languags.csv.  Missing this is only caught at runtime when called.

In mainwindow.py / setup_mainWindow(), you need to add the button to the main screen and its panes. Look at the existing code.  Make sure to select a new unique row / column for your button and text.  The button should call the button_xxxxx () routine defined above.

In settings.py, variable expected_time, you need to add an entry for the run_bash_script first parameter created earlier.  And define the entry with the time expected for the command. Clearly this time varies widely by platform and sometimes parameters. Much work needs to go in to refining this current, static, simplistic approach.