# Current situation

Currently, different extensions that define or use the gender field for FE users assign different meanings to different values of the field in the TCA:

| Extension            | Type              | no gender set   | male | female | diverse         | code |
|----------------------|-------------------|-----------------|--------|------|-----------------|------|
| `sr_feuser_register` | self-registration | 99              | 0      | 1    | (not available) | https://codeberg.org/sjbr/sr-feuser-register/src/branch/master/Resources/Private/Language/locallang_db.xlf#L66 |
| `femanager`          | self-registration | 99              | 0      | 1    | 2               | https://github.com/in2code-de/femanager/blob/v7/Resources/Private/Language/locallang_db.xlf#L36 |
| `sf_register`        | self-registration | (not available) | 1      | 2    | (3)             | https://github.com/evoWeb/sf_register/blob/develop/Resources/Private/Language/locallang.xlf#L18 |
| `feuserextrafields`  | field provider    | 99              | 0      | 1    | 2               | https://github.com/oliverklee/ext-feuserextrafields/blob/main/Resources/Private/Language/locallang.xlf#L15 |
| `onetimeaccount`     | self-registration | 99              | 0      | 1    | 2               | https://github.com/oliverklee/ext-onetimeaccount/blob/main/Resources/Private/Language/locallang.xlf#L36 |

