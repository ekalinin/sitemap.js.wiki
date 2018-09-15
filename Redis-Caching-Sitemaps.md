Why create your sitemap on every request, wasting precious computing power?
You need to cache your sitemap with Redis!

`> 	> app.dispensary.get('/dispensary_menus.xml', (req, res) => {`
`> > 		var sitemap_key = req.subdomains[0] + '_sitemap'`
`> > 		app.redis.get(sitemap_key, (err, sitemap_xml) => {`
`> > 			if(err)`
`> > 				return res.status(500).write(err).end()`
`> > 			if(sitemap_xml)`
`> > 				return res.status(200).header('Content-Type', 'application/xml').send(sitemap_xml).end()`
`> > 			app.db.dispensaries.findAll({`
`> > 				where: {`
`> > 					menu_enabled: 'Y'`
`> > 				},`
`> > 				attributes: [`
`> > 					'name',`
`> > 					'url_slug',`
`> > 					'city'`
`> > 				]`
`> > 			}).then(disp_rx => {`
`> > 				var disp_urls = new Array()`
`> > 				addLink(disp_rx[Symbol.iterator]())`
`> > 				function addLink(iter) {`
`> > 					var curr = iter.next()`
`> > 					if(curr.done) {`
`> > 						// is there a way to stream output instead of a block array dump?`
`> > 						require('sitemap').createSitemap({`
`> > 							hostname: app.nconf.get('protocol') + req.subdomains[0] + '.' + app.nconf.get('app:root'),`
`> > 							cacheTime: 600000,`
`> > 							urls: disp_urls`
`> > 						}).toXML((err, sitemap_xml) => {`
`> > 							if(err)`
`> > 								return res.status(500).send('sitemap error: ' + err).end()`
`> > 							app.redis.setex(sitemap_key, 7 * (24 * 60 * 60 * 1000), sitemap_xml, ret => {`
`> > 								res.status(200).header('Content-Type', 'application/xml').send(sitemap_xml).end()`
`> > 							})`
`> > 						})`
`> > 						return`
`> > 					}`
`> > 					curr = curr.value`
`> > 					// console.log(curr.name)`
`> > 					disp_urls.push({`
`> > 						url: curr.urlPath,`
`> > 						changefreq: 'daily',`
`> > 						priority: 0.8,`
`> > 						links: [{`
`> > 							lang: 'en',`
`> > 					    	url: curr.urlPath,`
`> > 					    }]`
`> > 					})`
`> > 					process.nextTick(ret => {`
`> > 						addLink(iter)`
`> > 					})`
`> > 				}`
`> > 			})`
`> > 		})`
`> > 	})`