
This project is mainly an effort to improve the current sampling on the Orcal tool as is stated on this [issue](https://github.com/orcasound/orcagsoc/issues/26). Three points of the issue were addressed 

* Add new sampling strategies to Orcaal, and analyze performance.
* Add Tensorboard visualizations to Orcaal for ML experts
* Experiment with the full Orcasound stream

As the new sampling strategies relied on embedding extraction the First phase was about building a pipeline extraction for different
models hosted on tensorflow hub, testing on several audio data and draw conclusions for the different embedding models. The first phase is condensed on this [repo](https://github.com/orcasound/orca-embeddings/) 

## Code Contributions
* Embedding extraction function with the required preprocessing for 3 models Vggish, Yamnet and humpack whale. [bf4497](https://github.com/orcasound/orca-embeddings/commit/bf44978c91eebdb6a4ae195791463387766bcd60), [4a7bd4](https://github.com/orcasound/orca-embeddings/commit/4a7bd4e271493d867aa9774368a7a2721d70c4bf)
* Experiments with embeddings on continous audio snippets and discrete clips [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Audio_embeddings.ipynb)
* Tensorflow projector tutorial to publish experiments with audio data [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Process_tensorflow_projector.ipynb)
* Embedding projector examples on the [orcaml repo data](https://github.com/orcasound/orcaml#Examples) with the 3 models. [b6a688](https://github.com/orcasound/orca-embeddings/commit/b6a688da2d405b8fb5d5f96d3219a13beb19ca43)
* Performance test on embedding extraction in a GPU/non-GPU environments with different audio lenghts [bbc1d4](https://github.com/orcasound/orca-embeddings/commit/bbc1d45e8691e1099442e812278726d4f269bb55), [Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Embeddings_performance.ipynb)
* Similarity Query examples using extracted embeddings[Notebook](https://github.com/orcasound/orca-embeddings/blob/main/notebooks/Embedding%20distances.ipynb)
* Added function to create animations from audios to see the time evoloution of the embedding together with the signal and the spectrogram representation [2114b8](https://github.com/orcasound/orca-embeddings/commit/2114b8993ebac0801cc4dafdc1802629fa81e851)







