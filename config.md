### Configuration

---
The ALiX is configured by an json object where many default parameters and behaviours are defined, such as the reference position, the view size, the default survey etc.

#### 1.Format

##### - Default basic settings
```
 {
		parentDivId: "aladin-lite-div",
		defaultView: {
			defaultSurvey: "DSS colored",
			field: {
				position: "M33",
				defaultFov: "0.5",
			},
			panelState: true
		},
		controllers: {
			historic: { },
			regionEditor: { },
			hipsSelector: { }
		}
}

```

If necessary, a local data sources can be defined as master resource in a external configuration object, which can be syncretized with the default basic configuration into one. The final configuration settings will be used in the initialization of ALiX.

The data source is defined by a templated URL. Users can also provide handlers called when sources are selected '==masterResource.actions.externalProcessing.handlerSelect()==' or deselected  '==masterResource.actions.externalProcessing.handlerDeselect()=='.


![sequence diagram](https://github.com/lmichel/alix/blob/master/Capture%20du%202018-12-14%2011-05-27.png)

##### - External settings example

```javascript
 {
		defaultView: {
			defaultSurvey: "DSS colored",
		},
		masterResource: {
			affichage :{
				location :{
				    url:"http://saada.unistra.fr/3xmmdr8/getqueryreport?query=Select%20ENTRY%20From%20MergedEntry%20In%20MERGEDCATALOGUE%0AWherePosition%20%7B%0A%20%20%20%20isInCircle(%22{$ra}%20{$dec}%22%2C%20{$fov}%2C%20-%2C%20ICRS)%0A%7D&format={$format}&protocol=auto",
					url_base: "http://saada.unistra.fr/3xmmdr8/getqueryreport?query={$query}&format={$format}&protocol=auto",
					url_query: "Select ENTRY From MergedEntry In MERGEDCATALOGUE WherePosition {isInCircle(($ra) ($dec), ($fov),-, ICRS)} {$limitQuery}",
					url_limit:  "Order By _n_detections desc Limit 15"
				},
				progressiveMode: false,
				queryMode: true,
				radiusUnit : 'arcmin',
				format : 'votable',
				label : "3XMM Catalogue",
				description: "Texte plus complet qui donne plus d'informations",
				display:true
			},	
			actions :{
				showAssociated :{
					active:true,
					name:'',
					id : '',
					format : {},
					label:"ACDS Sources",
					url : 'http://saada.unistra.fr/3xmmdr8/getalixassocie/acdslinks?oid={$oidsaada}&mode=aladinlite',
					description: "Show original data panel",
					handlerFadeOut: true,
					handlerDeleteSource: true
				},
				showPanel :{
					active:false
				},
				externalProcessing : {
					label: "Show details",
					description: "The function is called when we click a source. We can import other scripts to show more details about the source selected",	
					handlerSelect: function(data,showPanel){
						//CatalogMerged_mVc.draw(data,showPanel);
					},
					handlerInitial: function(){
						//SourceFilter_mVc.draw();
					}
				}
			}
		}		
}
```
#### 2.Annotation of master resource
- ##### Boolean
- [x] affichage.progressiveMode
>Charge the XMM sources in progressive mode or not.
==url_base+url_query+url_limit== (In this case, query mode must be true)
- [x] affichage.queryMode
>Show the XMM sources according to the query.
==url_base+url_query==
- [x] affichage.display
>The status of the menu panel is open in the initial page.
- [x] actions.showAssociated.active
>Show the associated sources when a XMM source is selected.
- [x] actions.showAssociated.handlerFadeout
>Once a XMM source is selected , all other sources fade out.
- [x] actions.showAssociated.handlerDeleteSource
>Delete the associated blue sources and unselect the source when we click the empty part of AladinLite.
- [x] actions.showPanel.active
>It's to show or hide the panel of detail. 


- ##### External Handler
- [x] handlerSelect

> The handlerSelect is called when we click a source.The data of the selected source and the status of the dataPanel will be exported. We can import other scripts to show more details about the source selected.

- [x] handlerDeselect
> The handlerDeselect is called when we deselect a source. For example we can add some self-cleaning function to refresh or reinitialize the ALiX etc.

- [x] handlerInitial
> The handlerInitial function will be called in the beginning when the web page is loaded.
- ##### String

#### 3.Example

When we implant ALiX into 3XMM catalog interface,the feature can be used to search, in the local database, additional data attached to the clicked source. It will provide an access to many datasets(spectra,timeseries,images...) associated to XMM sources selected on the current view.
```javascript
	handlerSelect: function(data,showPanel){
                	CatalogMerged_mVc.draw(data,showPanel);
					},
	handlerDeselect: function(){
					$('.CatalogMerged').css('display','none')
					},
	handlerInitial: function(){
						SourceFilter_mVc.draw();
					}
```
*CatalogMerged_mVc，SourceFilter_mVc belong to XcatDB project.*

[Check XcatDB Example to know well.](https://note.youdao.com/)