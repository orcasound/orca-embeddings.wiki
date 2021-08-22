
This [Gsoc project](https://summerofcode.withgoogle.com/projects/#5544745767534592) is mainly an effort to improve the current sampling on the Orcal tool as is stated on this [issue](https://github.com/orcasound/orcagsoc/issues/26) but ended up with a strong part of data visualization and embedding experimentation. Three points of the issue were addressed 

* Add new sampling strategies to Orcaal, and analyze performance.
* Add Tensorboard visualizations to Orcaal for ML experts
* Experiment with the full Orcasound stream

## First Phase
As the new sampling strategies relied on embedding extraction the First phase was about building a pipeline extraction for different
models hosted on Tensorflow hub, testing on several audio data and draw conclusions for the different embedding models. The first phase is condensed on this [repo](https://github.com/orcasound/orca-embeddings/) 

### Code Contributions 
* Embedding extraction function with the required preprocessing for 3 models Vggish, Yamnet and humpack whale. [bf4497](https://github.com/orcasound/orca-embeddings/commit/bf44978c91eebdb6a4ae195791463387766bcd60), [4a7bd4](https://github.com/orcasound/orca-embeddings/commit/4a7bd4e271493d867aa9774368a7a2721d70c4bf)
* Experiments with embeddings on continuous audio snippets and discrete clips [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Audio_embeddings.ipynb)
* Tensorboard projector tutorial to publish experiments with audio data [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Process_tensorflow_projector.ipynb)
* Embedding projector examples on the [orcaml repo data](https://github.com/orcasound/orcaml#Examples) with the 3 models. [b6a688](https://github.com/orcasound/orca-embeddings/commit/b6a688da2d405b8fb5d5f96d3219a13beb19ca43)
* Performance test on embedding extraction in a GPU/non-GPU environments with different audio lengths [bbc1d4](https://github.com/orcasound/orca-embeddings/commit/bbc1d45e8691e1099442e812278726d4f269bb55), [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Embeddings_performance.ipynb)
* Similarity Query examples using extracted embeddings [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Embedding%20distances.ipynb)
* Added function to create animations from audios to see the time evolution of the embedding together with the signal and the spectrogram representation [2114b8](https://github.com/orcasound/orca-embeddings/commit/2114b8993ebac0801cc4dafdc1802629fa81e851)

## Second Phase
After the embedding experimentation phase, the second phase was about integrating the workflows tested into the [Orcaal tool](https://github.com/orcasound/orcaal), All of the work is on the [embeddings branch](https://github.com/orcasound/orcaal/tree/embeddings)

### Code contributions 
* Integrate embedding extraction on the current preprocess pipeline [6cc23f](https://github.com/orcasound/orcaal/commit/6cc23feab9fe761e4444ac92e7a752a7e198ee78), [5403d3](https://github.com/orcasound/orcaal/commit/5403d397ba28900057e75e107f03ce606c3ad0b2)
* Added function to compute distances, similarity and representativeness from extracted embeddings [6f4bd27](https://github.com/orcasound/orcaal/commit/6f4bd27ea419502e582dbce47ea4ff05da064e6d)
* Added functions to test the app locally [bb1467](https://github.com/orcasound/orcaal/commit/bb14671ad8d34fce017f3d89b056bfbbb458427d)
* Added information metric to data returned in predict [410fad](https://github.com/orcasound/orcaal/commit/410fad82778d39a9ae4737c36879caa0b262d5e5)
* Generate files to publish embedding projector from preprocessed folders [e07d1c](https://github.com/orcasound/orcaal/commit/e07d1cc19501030c8f21e2d4b4dab41733f5db42)
* Analyze sampling strategies with embedding visualizations and clip listening[a106cfc](https://github.com/orcasound/orcaal/commit/a106cfc59e735c75828ef387cf3bfecdf9b2cf56)

## To do 

* Add the new information metric into the postgres database.
* Add endpoint to use the alternative metric.

## Blog posts

* [Beginning the summer with the sea sounds](https://www.orcasound.net/2021/07/15/beginning-the-summer-with-the-sea-sounds/)
* [Similarity and representation, another month of embedding experimentation](https://www.orcasound.net/2021/08/07/similarity-and-representation-another-month-of-embedding-experimentation/)







