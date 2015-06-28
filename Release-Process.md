Core 1.4.x
==========
1. Ensure the Profile and Legal modules are 'released' or finalized
2. Update the Routes translation: Install Zikula, **PageLock, Legal and Profile** locally and call the following command. Then commit (this is currently prevented from working by [this ticket](https://github.com/schmittjoh/JMSTranslationBundle/issues/201) and resolved by [this un-merged PR](https://github.com/schmittjoh/JMSTranslationBundle/pull/223)). Temporary workaroud:
   ```
cd vendor/jms/translation-bundle/JMS/TranslationBundle
git remote add cmfcmf git@github.com:cmfcmf/JMSTranslationBundle.git
git fetch cmfcmf
git checkout -b cmfcmf/fix-201
cd ../../../../../
   ```

   ```
php app/console translation:extract template --dir=system --output-format=po --output-dir=app/Resources/translations --enable-extractor=jms_i18n_routing --dir=lib/Zikula/Bundle
   ```
   ```
cd vendor/jms/translation-bundle/JMS/TranslationBundle
git checkout origin/master
cd ../../../../../
   ```
3. Wait for the Jenkins Build to finish. Promote the build to QA and lock it ("Keep this build forever").
4. Download and install the Jenkins Build and very briefly check if it works.
5. Create the build promotion ticket (Template: https://github.com/zikula/core/wiki/QA-Testing-Issue-Template).
6. Add a new Release at GitHub. Select `This is a pre-release` if it is a RC. Make sure to replace release date and promotion ticket url. The Jenkins Build files should be copied automatically to the GitHub Release. The Release as well as a pending news article should appear at http://zikula.org.
7. Activate the news article at http://zikula.org.
8. Post on Twitter and Facebook (@todo, automate this process).

Core 1.3.x
==========
1. Ensure the 1.3-compatible Profile and Legal modules are 'released' or finalized
2. Update the POT file and commit.
3. Wait for the Jenkins Build to finish.
4. Download and install the Jenkins Build and very briefly check if it works.
5. Add a new Release at GitHub.
6. The Jenkins Build files should be copied automatically to the GitHub Release.
7. The Release should appear at http://zikula.org.

The Release Process
===================
![](https://www.lucidchart.com/publicSegments/view/55903985-3db4-49e6-b7fc-67dc0a005377/image.png)