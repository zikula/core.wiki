1. Update the POT file and commit.
2. Update the Routes translation: Install Zikula locally and call the following command. Then rename the file to `routes.pot` and commit.

   ```
php app/console translation:extract template --dir=system --output-format=po --output-dir=app/Resources/translations --enable-extractor=jms_i18n_routing --dir=lib/Zikula/Bundle
   ```
3. Wait for the Jenkins Build to finish.
4. Download and install the Jenkins Build and very briefly check if it works.
5. Add a new Release at GitHub.
6. The Jenkins Build files should be copied automatically to the GitHub Release.
7. The Release should appear at http://zikula.org.