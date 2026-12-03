
# About the roadmap

We utilise the `Now-Next-Later` format to express our current and future work on Archivematica and its [dependencies](https://contributors.artefactual.com/dependencies.html#archivematica). This allows us to communicate our work openly, while maintaining flexibility and the ability to make new discoveries to support the project. Rather than being time bound, we acknowledge the complexity of software development and the need to be innovative and product led. 

The [Now](https://github.com/archivematica/Issues/wiki/Archivematica-Roadmap/#now) category acknowledges the release and other high priority work we are currently undertaking. This work is viable and clearly defined. Some of this work might be project-related, but not for the next release. We use [milestones](https://github.com/archivematica/Issues/milestones) to group issues together for the current release. Viewing a milestone will give you all the issues being addressed, even if they are not expressed in this roadmap. Milestones will always have the most up-to-date release information. If an issue is not tagged to a milestone then it is not going to be included in the release.


The [Next](https://github.com/archivematica/Issues/wiki/Archivematica-Roadmap/#next) section of the roadmap articulates the upcoming problems being scoped and is always dependent on the outcomes of current work. This can include reprioritised work. There is always space to add to it as we move it to the Now category.  


The [Later](https://github.com/archivematica/Issues/wiki/Archivematica-Roadmap/#later) work characterises our long-term goals for Archivematica. They are things we would like to tackle, but the research to better understand the problem has not been done. Sometimes the work in Later is broad in scope, ready to be broken into smaller, viable tasks. There is no time limit to things residing in the Later category. 


# Archivematica Roadmap
_Updated: 3 December 2026_

### Now

* Reviewing deployment methods for Archivematica
* Security reviews
* 1.19 release - [view milestone](https://github.com/archivematica/Issues/milestone/29) or [triage-release-1.19 label](https://github.com/archivematica/Issues/issues?q=is%3Aissue%20state%3Aopen%20label%3Atriage-release-1.19)
  * [Address slow store_aip tasks when replicating to a large BackBlaze bucket with rclone](https://github.com/archivematica/Issues/issues/1743) - community contribution, Storage Service
  *  * [Improve resilience of XML metadata validation](https://github.com/archivematica/Issues/issues/1810) -- community contribution
  * Make Archivematica compatible with [Ubuntu 26.04](https://github.com/archivematica/Issues/issues/1816)
  * [Fix dashboard timeouts in S3 Transfer Sources with 100k+ objects](https://github.com/archivematica/Issues/issues/1755)
  * [Remove Python 3.9](https://github.com/archivematica/Issues/issues/1760)
  * [Delete AIP via API](https://github.com/archivematica/Issues/issues/1696)
  * [Django upgrade](https://github.com/archivematica/Issues/issues/1773) to 5.2
  * Replace `pip` with `uv`
  * Upgrade to [MySQL 8.4](https://github.com/archivematica/Issues/issues/1779)
  * Remove the [Appraisal tab](https://github.com/archivematica/Issues/issues/1776)
  * Drop [Angular](https://angular.dev/) 1.x and upgrade [jQuery](https://jquery.com/) library 
  * Update [PRONOM version](https://github.com/archivematica/Issues/issues/1778)
  * Transfer browser improvements, including [giving immediate feedback when hitting "Start Transfer" button](https://github.com/archivematica/Issues/issues/1011)
  * Fix bug: [re-ingesting uncompressed AIP results in processingMCP.xml file in bag](https://github.com/archivematica/Issues/issues/1813)
  * [Stop disable replica locations from making replicas](https://github.com/archivematica/Issues/issues/1809)
  * Dspace transfers can incorrectly group license files as original files](https://github.com/archivematica/Issues/issues/1808)
 

### Next
                                                          
* 1.20 release planning - milestone pending
* Elasticsearch upgrade to 9.x
* Django upgrade to 6.2
* Extend API coverage 
* Tools extension API
* Preservation planning API
* AIP versioning investigations and design
* Pagination for transfer and ingest tabs
* Ability to download normalization reports


### Later

* Simplify PRONOM updates
* Improve process for tool updating
* Remove [externals](https://github.com/artefactual/archivematica/tree/qa/1.x/src/archivematica/archivematicaCommon/externals)
* Investigate simplifying UI (E.g. More intuitive preservation planning tab)
* Remove need for multiple pipelines
* Extend options for user permissions
* Improve error reporting
* Model Intellectual Entities in AIP metadata
* Investigate extended functionality and performance
  * Running Fixity from the UI
  * Moving and migrating AIPs
  * DIP on demand
  * AIP creation reports
  * Extend [Stored AIP reporting](https://github.com/archivematica/Issues/issues/1770)
