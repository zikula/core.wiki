Core 1.4.x
==========
1. Ensure the Profile and Legal modules are 'released' or finalized
2. Update the POT file and commit.
3. Update the Routes translation: Install Zikula locally and call the following command. Then rename the file to `routes.pot` and commit.

   ```
php app/console translation:extract template --dir=system --output-format=po --output-dir=app/Resources/translations --enable-extractor=jms_i18n_routing --dir=lib/Zikula/Bundle
   ```
(this is currently prevented from working by [this ticket](https://github.com/schmittjoh/JMSTranslationBundle/issues/201) and resolved by [this un-merged PR](https://github.com/schmittjoh/JMSTranslationBundle/pull/223))
4. Wait for the Jenkins Build to finish. Promote the build to QA and lock it ("Keep this build forever").
5. Download and install the Jenkins Build and very briefly check if it works.
6. Add a new Release at GitHub.
7. The Jenkins Build files should be copied automatically to the GitHub Release.
8. The Release should appear at http://zikula.org.

Core 1.3.x
==========
1. Ensure the 1.3-compatible Profile and Legal modules are 'released' or finalized
2. Update the POT file and commit.
3. Wait for the Jenkins Build to finish.
4. Download and install the Jenkins Build and very briefly check if it works.
5. Add a new Release at GitHub.
6. The Jenkins Build files should be copied automatically to the GitHub Release.
7. The Release should appear at http://zikula.org.