Steps to install components required to build and run RestKit XCTests:
1. Documentation links (slightly dated but useful) 
https://github.com/RestKit/RestKit/wiki/Unit-Testing-with-RestKit
https://code.google.com/p/xe-tools/source/browse/trunk/iOS/XEMobile%20HD/RestKit/Docs/TESTING.md

2. Check out RestKit branch to a new XCODE work space and install the PODS
[From RestKit work space directory]
pod install

It is a good idea to also checkout the master RestKit branch to a separate workspace and install the pods in order to be able to perform a baseline test.

Note: for the feature/afnetworking-2.0 branch as at 2015-06-25 it is first necessary to edit the podfile.lock and RestKit.podspec files and change all references to AFNetworking versions to '2.4.0' otherwise there will be a conflict between the test target AFN versions and the pod version and the test target will not build. This will not be a problem once all dependancies on AFN are removed. As at 2015-06-25 there were also changes required to RKManagedObjectRequestOperation.copyWithZone and to 3 test classes: RKManageObjectRequestOperationTest, RKHTTPRequestOperationTest and RKObjectManagerTest. These changes should be committed in the next 24 hours.  

3. Install gems required to run server.rb for network tests:
[From RestKit work space directory]
>sudo gem install bundler 
>bundle install
Then to start the server:
>rake server 

4. In XCODE select product/ build for test and then test.
The test cases do take about 30 minutes to run on a Mac Mini, longer than that and there is a problem, it is possible to determine which test is currently executing from the XCODE navigation pane 