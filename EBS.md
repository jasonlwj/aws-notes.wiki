# Elastic Block Storage


## Amazon Elastic Block Store (EBS)
* A virtual disk in the cloud that provides storage for EC2 instances


	* EBS volumes are placed in a specific AZ and auto-replicated within that AZ
	* EBS Volume Types
		* General Purpose SSD (GP2)
			* 3 IOPS/GB, up to 10,000IOPS
		* Provisioned IOPS SSD (IO1)
			* for I/O intensive apps
			* up to 20,000IOPS
		* Throughout Optimized HDD (ST1)
			* for big data, data warehousing, log processing
			* HDD volumes cannot be a boot volume
		* Cold HDD (SC1)
			* lowest cost storage
			* for cheap, infrequent access