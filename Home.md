Welcome to the setu wiki!

Basic Proxy

{
	"config": {
		"base_url": "/api"
	},
	"calls": {
		"browse": {
			"url": "/browse?category=:category",
			"method": "GET",
			"actions": {
				"browse_response": {
					"url": "/browse?category=:category",
					"method": "GET",
					"client": "spider"
				}
			}
		}
	}
}


End Points

{
	"spider": {
		"hostname": "http://flo-ci-rrr-1.nm.flipkart.com",
		"port": 18900,
		"connection_timeout": 5000
	}
}
