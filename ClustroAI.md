# ClustroAI Documentation

## **Introduction**

**ClustroAI** offers affordable AI inference services using available edge computing resources. With **ClustroAI**, benefits include:

### For AI Users:

- Access inference through an API for renowned open-source models at a fraction of the price (saving up to 80% compared to replicate.com).
- Host your serverless inference API tailored to your specific model.

### For GPU Owners:

- Become a part of ClustroAI's worker fleet and monetize your spare resources effortlessly.

## **Key Concepts**

### Model

A **Model** points to the model you wish to serve. It requires:
- A repo URL with the function code.
- If using HuggingFace models, no need to store parameter files in the repo.
- Essential details like the invokable file and function name.

To serve your model, **ClustroAI** imports the invoke function, loads parameters into the GPU, and caters to requests. [Public repo examples provide further insight](#).

### Inference Job

An **Inference Job** establishes the model's serving endpoint. Once an inference job is set up, you can utilize `invoke` or `invoke_sync` APIs based on the job ID.

### Invocation

**Invocation** means triggering the inference job API for a single inference run. Job invocations are received, queued, and managed by designated workers. Post-completion, results populate the invocation, updating its status. Use `invoke` or `invoke_sync` on an inference job to initialize a new invocation.

### Worker

A **Worker** is an external GPU node affiliated with the worker fleet. ClustroAI seamlessly allocates jobs to these workers, deploys the model, and begins the service. Workers earn rewards during both:
- **Serving Time**: The model is downloaded and loaded while awaiting requests. Due to minimal power usage, rewards are comparatively lower.
- **Processing Time**: The actual period when inferences occur.

## **User Guide**

As we're in the development phase, you can test our API for renowned open-source models without any charges. Here's how:

1. **Sign Up**: Register at [ClustroAI Sign Up](https://console.clustro.ai/user/signup). Post-registration, you'll receive a verification email. Following verification, access the console.

2. **Access Models**: We're enhancing support for personalized models and inference jobs. For now, test with the available public inference jobs.

3. **Test Invocation**: Navigate to "Test Invocation" under Tools in the console. Here, select an inference job and initiate with a JSON input. Input formats may support argument passage, contingent on the model's invoke function. For open-source models, consult the public model repo.

For comprehensive details on using the inference via the API, review our [API documentation](#). Given our limited worker base, there may be delays based on queue length. If you seek dedicated workers, [contact us](#).