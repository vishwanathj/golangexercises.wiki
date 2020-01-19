https://golang.org/doc/

https://golang.org/doc/install

https://golang.org/doc/code.html

https://gowebexamples.com/hello-world/

https://golangbot.com/golang-tutorial-part-1-introduction-and-installation/

https://thenewstack.io/make-a-restful-json-api-go/

https://grpc.io/docs/quickstart/go.html

https://medium.com/@benbjohnson/standard-package-layout-7cdbc8391fc1

https://hackernoon.com/make-yourself-a-go-web-server-with-mongodb-go-on-go-on-go-on-48f394f24e --> prototyped (https://github.com/eamonnmcevoy/go_rest_api)

https://www.jetbrains.com/help/go/install-and-set-up-product.html

https://github.com/vektra/mockery

https://coderwall.com/p/_fmbug/go-get-path-to-current-file

Setting GOROOT in GOLAND ( https://github.com/go-lang-plugin-org/go-lang-idea-plugin/issues/2434 ) on MAC
- you can use ⌘+shift+G in finder and enter /usr/local/go
- setup a soft link as follows
   sudo ln -s /usr/local/go/ /Users/<username>/gosdk
   Next, from goland IDE, open preferences, go to Go->GOROOT and point to the symlink just created.
   (NOTE: I had to do the above as I was not able to point directly to /usr/local/go/ from goland GUI)

http://json2struct.mervine.net/ --> Utility that converts json to golang struct

http://ghodss.com/2014/the-right-way-to-handle-yaml-in-golang/

https://stackoverflow.com/questions/50889485/how-should-i-handle-uuid-fields-using-mgo

https://www.reddit.com/r/golang/comments/78s0xs/how_to_initialized_a_nested_struct/

https://darahayes.com/publishing-golang-libraries-comprehensive-guide/

https://nordicapis.com/7-frameworks-to-build-a-rest-api-in-go/

http://p.agnihotry.com/post/understanding_the_context_package_in_golang/

code review related:
====================
https://github.com/golang/go/wiki/CodeReviewComments#imports

golang configuration related
============================
- https://container-solutions.com/golang-configuration-in-12-factor-applications/
- http://pradippatil.com/post/viper/
- https://github.com/spf13/viper
- https://medium.com/@felipedutratine/manage-config-in-golang-to-get-variables-from-file-and-env-variables-33d876887152
- http://ctobyday.com/golang-configuration
- https://stackoverflow.com/questions/26537806/how-to-access-flags-outside-of-main-package

golang project structure
=========================
- https://github.com/golang-standards/project-layout
- https://flaviocopes.com/go-filesystem-structure/

golang Dependency management
=============================
- https://golang.github.io/dep/docs/introduction.html
- https://stackoverflow.com/questions/45224563/how-to-specify-the-exact-version-of-a-dependency

golang protobug related
=======================
- https://medium.com/@erika_dike/installing-the-protobuf-compiler-on-a-mac-a0d397af46b8
- https://apple.stackexchange.com/questions/108513/cant-exec-glibtoolize-no-such-file-or-directory

Microservices and Golang
========================
- https://ewanvalentine.io/microservices-in-golang-part-1/
- https://github.com/johanbrandhorst/grpc-json-example
- https://medium.com/@amsokol.com/tutorial-how-to-develop-go-grpc-microservice-with-http-rest-endpoint-middleware-kubernetes-daebb36a97e9
- https://mycodesmells.com/post/http-server-from-grpc-with-gateway

Docker and golang
=================

https://medium.com/@xcoulon/straightforward-multi-stage-build-with-a-single-dockerfile-and-a-makefile-dd558fd9acff

https://github.com/alextanhongpin/go-docker-multi-stage-build

https://github.com/frankgreco/gobuild/blob/master/Dockerfile

Makefiles
==========

https://blog.frankgrecojr.com/gobuild/

https://github.com/thockin/go-build-template

https://sahilm.com/makefiles-for-golang/

http://3musketeers.io/

https://sohlich.github.io/post/go_makefile/

https://ops.tips/blog/minimal-golang-makefile/

https://medium.com/pantomath/go-tools-gitlab-how-to-do-continuous-integration-like-a-boss-941a3a9ad0b6

https://stackoverflow.com/questions/48128470/jenkins-cant-open-make

http-handlers testing links
============================
https://www.digitalflapjack.com/blog/2018/4/10/better-testing-for-golang-http-handlers

https://github.com/gorilla/mux

https://blog.questionable.services/article/testing-http-handlers-go/

https://www.reddit.com/r/golang/comments/62n0za/having_issues_testing_http_handlers/

https://www.digitalflapjack.com/blog/2018/4/10/better-testing-for-golang-http-handlers

https://gist.github.com/cespare/4992458 --> Example of testing Go HTTP servers using httptest.Server

https://github.com/peterbourgon/mergemap

Top 10 imported GO repos
https://medium.com/@_orcaman/most-imported-golang-packages-some-insights-fb12915a07

Testing related
===============
- https://github.com/vfarcic/go-demo
- http://peter.bourgon.org/go-in-production/#testing-and-validation   (A GOOD READ)
- https://golang.org/doc/go1.10#test (note the point about test caching)

Security related
================
- https://github.com/securego/gosec
- https://www.kaihag.com/https-and-go/
- https://brendanr.net/blog/go-docker-https/

Golang tools
============
- https://blog.golang.org/cover
- https://blog.sideci.com/lets-use-go-vet-the-standard-tool-for-analyzing-go-s-source-code-59435ea71059
- https://www.ueber.net/who/mjl/blog/p/experiences-with-go-modules/
- https://medium.com/@prasincs/open-source-static-analysis-for-security-in-2018-part-3-go-8018507568bb

JSON schema example (not golang related)
========================================
- http://geraintluff.github.io/json-schema/example2.html
- https://json-schema-validator.herokuapp.com/index.jsp
- https://github.com/epoberezkin/ajv/issues/139
- https://stackoverflow.com/questions/49442799/validate-yaml-schema-with-golang-semantic-check
- https://github.com/santhosh-tekuri/jsonschema
- https://json-schema.org/latest/json-schema-validation.html (A Must Read)
- https://medium.com/@lestrrat/json-schema-and-go-3c7439959077 (Review this to see if it can be used)
- https://www.liquid-technologies.com/online-json-to-schema-converter
- https://github.com/alecthomas/jsonschema
- http://json-schema.org/learn/getting-started-step-by-step.html
- https://json-schema.org/understanding-json-schema/

Regex related links
===================
- http://www.marcusoft.net/2008/11/regular-expression-for-even-number.html
- https://regex101.com/
- http://blog.markhatton.co.uk/2011/03/15/regular-expressions-for-ip-addresses-cidr-ranges-and-hostnames/

Mongo and golang
================
- https://github.com/donvito/learngo/tree/master/mongo-microservice
- https://medium.com/@mvmaasakkers/writing-integration-tests-with-mongodb-support-231580a566cd
- https://medium.com/@amsokol.com/new-official-mongodb-go-driver-and-google-protobuf-making-them-work-together-6357b0118f3f

Jenkins for golang
==================
- https://stefanprodan.com/2016/continuous-integration-with-jenkins-and-disposable-containers/
- https://medium.com/pantomath/go-tools-gitlab-how-to-do-continuous-integration-like-a-boss-941a3a9ad0b6
- https://stackoverflow.com/questions/10498554/jenkins-linking-to-my-local-git-repository [Use the mounting the git repository folder approach]
- https://mohitgoyal.co/2017/02/15/upgrade-jenkins-server-to-a-new-version/
- https://zpjiang.me/2017/08/09/Setup-Jenkins-for-Go-Projects/
- https://medium.com/@hakdogan/an-end-to-end-tutorial-to-continuous-integration-and-continuous-delivery-by-dockerize-jenkins-f5b9b45b610d
- https://stackoverflow.com/questions/48128470/jenkins-cant-open-make
- https://github.com/envimate/golang-coverage-report  && https://wiki.jenkins.io/display/JENKINS/Plugin+tutorial
- https://github.com/t-yuki/gocover-cobertura

LOGGING Related
- https://www.alexedwards.net/blog/making-and-using-middleware (Logging to Files)