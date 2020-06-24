## Release Schedule

* Weekly release: patch version at the end of every week for routine bugfix (anytime for urgent bugfix).
* Monthly release: minor version every month for new features.
* Major version release is not included in this schedule for breaking change and new features.

## Releasing Process(building on azure)

* Review and merge pull requests
* Run the release script locally `npm run stage-release`
  * Change version number
  * Edit changelog
  * Push library release
* Submit a PR for releasing
* After successful CI, go to azure pipe

![image](https://user-images.githubusercontent.com/23337087/85517623-06631c00-b632-11ea-8f8e-d6708bff0ef5.png)

* Click below to enter the release

![image](https://user-images.githubusercontent.com/23337087/82567213-a6e79b80-9baf-11ea-89d9-b9decaaf6c81.png)

* Click 'Publish' button to publish NPM, need to approve
* Click 'Deploy' button to update website
  * You can wait for the cron to update the website automatically or you can login in to that server using the username and password we shared internally

![image](https://user-images.githubusercontent.com/23337087/82567438-f4640880-9baf-11ea-8500-f6b32f48dfb2.png)

* Merge the release PR to branch master
* Launch a release on https://github.com/NG-ZORRO/ng-zorro-antd/releases
* Update the official blog at https://github.com/NG-ZORRO/blog (for major and minor versions)
* Tweet about it, with links to the official website and the release note page

## Packers

The following members should take turns to release:

* @vthinkxie 
* @simplejason
* @hsuanxyz
* @wenqi73
* @wendzhue 
* @chensimeng 