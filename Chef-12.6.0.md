## Building Chef Client 12.6.0

The Chef Client 12.6.0 code can be built for a Linux on z System running RHEL 7.1/6.6 or SLES 12/11 by following these instructions (Chef is available at https://www.chef.io/ and the github repository for the client can be found at https://github.com/chef/chef):

**General Notes:**	 
_i) When following the steps below please use a standard permission user unless otherwise specified._  
_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._



# Building Chef Client on RHEL 7.1/6.6 or SLES 12/11

NOTE: When following the steps below please use a standard permission user unless otherwise specified.

1. Install the build time dependencies

	For RHEL 7.1 
    ```
      yum install -y git ruby ruby-devel rubygems rubygem-bundler gcc make wget which tar
    ```
	
    For RHEL 6.6 

	```
      yum install -y git gcc make wget tar       
    ```
    
	For SLES 11

	```
      zypper install -y git gcc make wget tar   
            
    ```

	For SLES 12

	```
      zypper install -y git ruby2.1 ruby2.1-devel ruby2.1-rubygem-bundler gcc make which tar
       
    ```
    
2. For RHEL 6.6 and SLES 11 you will need to build Ruby 2+ directly 

	The Ruby version available on the RHEL 6.6 and SLES 11 package repositories is 	too low level, it needs to be at version 1.9.3+, so build and install Ruby yourself 	following the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby). Once you have completed the Ruby install 			continue to follow the process below
    
    
3. Move to the location you wish to store the Chef source in

	```
      cd /<source_root>/
    ```

4. Clone the github Chef client repository checkout the correct version

	```
      git clone https://github.com/chef/chef.git
	  cd /<source_root>/chef
	  git checkout 12.6.0
    ```

5. Skip this step if you are on RHEL 7.1, on all other OS correct the gem environment for a standard user

	```
      export GEM_HOME=/home/<USER>/.gem/ruby
	  export PATH=/home/<USER>/.gem/ruby/bin:$PATH
    ``` 

    For SLES 12
 
	```
      export PATH=$PATH:/<source_root>/chef/bin
    ```
        
	Where <USER> is the standard user you are installing under.
Note: Run gem env to verify the state of the environment, if later on you have issues installing / running ruby gems please ensure the environment is set correctly.

6. Install the required version of the bundler ruby gem

	```
      gem install bundler -v '1.7.3'
    ```

8. Use bundler to install Chef Client's ruby gem dependencies

	```
      sudo bundle install
    ```
9. Comment out the rdoc/task line in the Rakefile as below

	```
      require 'rubygems/package_task'
	  #require 'rdoc/task'
	  require_relative 'tasks/rspec'
    ```
    
10. Build the Chef Client ruby gem packages

	```
      bundle exec rake gem
    ```

11. Install the gem you just built

	```
      ls pkg/*.gem | grep -v mingw32 | xargs sudo gem install
    ```    
12. Chef client is now built and installed (verify with chef-client or knife)


## Testing Chef Client

If you'd like to test the Chef client you've just built and installed, just follow the steps below:

1. Run the test suite
   	
   ```
      cd /<source_root>/chef/
	  bundle exec rake spec
   ```  
	 To run a Single Test File
   ```  
	  bundle exec rspec spec/PATH/TO/FILE_spec.rb
   ```  
	 To Run a Subset of Tests
   ```
	 bundle exec rspec spec/PATH/TO/DIR
   ```
   
2. Notes on Verification Test Failures (not specific to Linux on z Systems)  
  * If below test case failed, 
    *  Failure 1: _knife download When the Chef server is in Enterprise mode when the chef repo is empty knife download / downloads everything_
    
       add following lines in ``` it 'knife download / downloads everything' do``` method of ```spec/integration/knife/download_spec.rb``` file:
    ```
      Created /acls/containers/policy_groups.json
      Created /containers/policy_groups.json
  ```   

  * If below test cases failed,  
    * Failure 2: _knife list When the Chef server is in Enterprise mode and is empty knife list -R / returns everything_
    * Failure 3: _knife list When the Chef server is in Enterprise mode knife list -R / returns everything_

    Modify ```spec/integration/knife/list_spec.rb ``` as follows:
    Add ```policy_groups.json``` in ```/acls/containers:``` and in ```/containers:``` tags in ```it 'knife list -R / returns everything' do``` method of ``` when_the_chef_server "is in Enterprise mode", :osc_compat => false, :single_org => false do``` section. It should look like following :

    ```
      /acls/containers:
      clients.json
      containers.json
      cookbook_artifacts.json
      cookbooks.json
      data.json
      environments.json
      groups.json
      nodes.json
      policies.json
      policy_groups.json
      roles.json
      sandboxes.json
  ```

        and

    ```
      /containers:
      clients.json
      containers.json
      cookbook_artifacts.json
      cookbooks.json
      data.json
      environments.json
      groups.json
      nodes.json
      policies.json
      policy_groups.json
      roles.json
      sandboxes.json
  ```  
_**Note:** Please note that there are two methods naming ```it 'knife list -R / returns everything' do``` in ```./spec/integration/knife/list_spec.rb``` file. Update both the methods with above lines._  

3. Visit https://github.com/chef/chef#testing for more   

## References:

https://github.com/chef/chef.git